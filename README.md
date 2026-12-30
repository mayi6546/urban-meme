#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
LibreTV 源抓取脚本
规则：
1. 点播存活 < 6 个，不覆盖原有源文件
2. 成功生成新文件时自动备份到 _backups
3. 输出 maintain.log 记录变更
"""

import json
import os
import shutil
import time
from concurrent.futures import ThreadPoolExecutor, as_completed
from urllib.parse import urlparse

import requests
from requests.packages.urllib3.exceptions import InsecureRequestWarning

requests.packages.urllib3.disable_warnings(InsecureRequestWarning)

# ============ 配置区 ============
LIVE_CANDIDATES = [
    "https://live.zhi35.com/iptv.m3u",
    "https://live.zbds.top/tv/iptv4.m3u",
    "https://iptv-org.github.io/iptv/index.m3u",
    "https://raw.githubusercontent.com/YueChan/Live/main/IPTV.m3u",
    "https://raw.githubusercontent.com/Kimentanm/aptv/master/m3u/iptv.m3u",
]

VOD_CANDIDATES = [
    ("量子资源", "http://cj.lziapi.com/api.php/provide/vod"),
    ("非凡资源", "http://cj.ffzyapi.com/api.php/provide/vod"),
    ("暴风资源", "https://bfzyapi.com/api.php/provide/vod"),
    ("优质资源", "https://api.yzzy-api.com/inc/api_mac10.php/provide/vod"),
    ("百度资源", "https://api.apibdzy.com/api.php/provide/vod"),
    ("光速资源", "https://api.guangsuapi.com/api.php/provide/vod"),
    ("金鹰资源", "https://jyzyapi.com/api.php/provide/vod"),
    ("红牛资源", "https://www.hongniuzy2.com/api.php/provide/vod"),
    ("魔都资源", "https://caiji.moduapi.cc/api.php/provide/vod"),
    ("无尽资源", "https://api.wujinapi.com/api.php/provide/vod"),
    ("新浪资源", "https://api.xinlangapi.com/xinlangapi.php/provide/vod"),
    ("豪华资源", "https://hhzyapi.com/api.php/provide/vod"),
    ("如意资源", "https://cj.rycjapi.com/api.php/provide/vod"),
    ("360资源", "https://360zy.com/api.php/provide/vod"),
    ("爱坤资源", "https://ikunzy.vip/api.php/provide/vod"),
    ("U酷资源", "https://api.ukuapi.com/api.php/provide/vod"),
]

TIMEOUT = 8
MIN_VOD_SAVE = 6
MAX_LIVE = 10
MAX_VOD = 20
HEADERS = {"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"}

FILE_NAME = "libretv-sources.json"
BACKUP_DIR = "_backups"
LOG_FILE = "maintain.log"


# ============ 工具函数 ============
def load_old_sub():
    if not os.path.exists(FILE_NAME):
        return None
    try:
        with open(FILE_NAME, "r", encoding="utf-8") as f:
            return json.load(f)
    except Exception:
        return None


def save_backup():
    if not os.path.exists(BACKUP_DIR):
        os.makedirs(BACKUP_DIR, exist_ok=True)
    ts = time.strftime("%Y%m%d_%H%M%S")
    shutil.copy2(FILE_NAME, os.path.join(BACKUP_DIR, f"libretv-sources_{ts}.json"))


def write_log(old_sub, new_live, new_vod):
    now = time.strftime("%Y-%m-%d %H:%M:%S")
    old_vod_names = set()
    old_live_urls = set()
    if old_sub:
        old_vod_names = {i["name"] for i in old_sub.get("sources", [])}
        old_live_urls = {i["url"] for i in old_sub.get("liveSources", [])}

    new_vod_names = {i["name"] for i in new_vod}
    new_live_urls = {i["url"] for i in new_live}

    added_vod = new_vod_names - old_vod_names
    removed_vod = old_vod_names - new_vod_names
    added_live = new_live_urls - old_live_urls
    removed_live = old_live_urls - new_live_urls

    line = (
        f"[{now}] "
        f"vod_total:{len(new_vod)}, live_total:{len(new_live)} | "
        f"vod_add:{added_vod}, vod_del:{removed_vod} | "
        f"live_add:{added_live}, live_del:{removed_live}\n"
    )
    with open(LOG_FILE, "a", encoding="utf-8") as f:
        f.write(line)


# ============ 直播源抓取 ============
def fetch_live_source(url: str, name: str = None):
    try:
        resp = requests.get(url, timeout=TIMEOUT, headers=HEADERS, verify=False)
        if resp.status_code == 200 and "#EXTM3U" in resp.text[:500]:
            return {
                "name": name or urlparse(url).netloc,
                "url": url,
            }
    except Exception as e:
        print(f"[直播失败] {url} -> {e}")
    return None


def collect_live_sources():
    results = []
    with ThreadPoolExecutor(max_workers=6) as pool:
        futures = {
            pool.submit(fetch_live_source, url, f"直播源-{i+1}"): url
            for i, url in enumerate(LIVE_CANDIDATES)
        }
        for fut in as_completed(futures):
            r = fut.result()
            if r:
                results.append(r)
    return results[:MAX_LIVE]


# ============ 点播源探活 ============
def check_vod_source(name: str, api: str):
    test_url = f"{api}?ac=videolist&wd=test"
    try:
        resp = requests.get(test_url, timeout=TIMEOUT, headers=HEADERS, verify=False)
        if resp.status_code != 200:
            return None
        data = resp.json()
        if isinstance(data, dict) and "list" in data:
            return {"name": name, "url": api}
    except Exception as e:
        print(f"[点播失败] {name} -> {e}")
    return None


def collect_vod_sources():
    results = []
    with ThreadPoolExecutor(max_workers=8) as pool:
        futures = {
            pool.submit(check_vod_source, name, api): name
            for name, api in VOD_CANDIDATES
        }
        for fut in as_completed(futures):
            r = fut.result()
            if r:
                results.append(r)
    return results[:MAX_VOD]


# ============ 主流程 ============
def build_subscription():
    old_sub = load_old_sub()

    print("[1/3] 抓取直播源...")
    live_sources = collect_live_sources()
    print(f"    可用直播源: {len(live_sources)} 个")

    print("[2/3] 探活点播源...")
    vod_sources = collect_vod_sources()
    print(f"    可用点播源: {len(vod_sources)} 个")

    # 核心判断：点播不够最低数量，直接终止，不覆盖
    if len(vod_sources) < MIN_VOD_SAVE:
        print(f"[警告] 存活点播源只有 {len(vod_sources)}，小于 {MIN_VOD_SAVE}，放弃更新，保留旧文件。")
        write_log(old_sub, live_sources, vod_sources)
        return False

    subscription = {
        "version": 2,
        "name": f"LibreTV-Auto-{time.strftime('%Y%m%d')}",
        "sources": vod_sources,
        "liveSources": live_sources,
    }

    print("[3/3] 写入新文件 + 备份...")
    # 先备份旧的（存在才备份）
    if os.path.exists(FILE_NAME):
        save_backup()

    with open(FILE_NAME, "w", encoding="utf-8") as f:
        json.dump(subscription, f, ensure_ascii=False, indent=2)

    write_log(old_sub, live_sources, vod_sources)
    print("✅ 更新完成。")
    return True


if __name__ == "__main__":
    build_subscription()
