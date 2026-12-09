import feedparser
import json
from pathlib import Path

FEED_URLS = [
    "https://www.xinhuanet.com/politics/rss.xml"
]
OUT_PATH = Path("news/news.json")
SEEN_PATH = Path("news/seen.txt")
MAX_ITEMS = 10
KEYWORDS = [
    "高质量发展", "共同富裕", "全过程人民民主", "新发展理念",
    "人民安全", "社会主义法治国家", "首要任务", "创新", "协调",
    "绿色", "开放", "共享", "中国式现代化", "总体国家安全观",
    "新发展格局", "乡村振兴", "基层治理", "科技创新", "国家安全"
]

def load_seen():
    if not SEEN_PATH.exists():
        return set()
    with SEEN_PATH.open("r", encoding="utf-8") as f:
        return {line.strip() for line in f if line.strip()}

def save_seen(seen_set):
    with SEEN_PATH.open("w", encoding="utf-8") as f:
        for t in seen_set:
            f.write(t + "\n")

def make_blank(title: str, summary: str):
    text_candidates = [title, summary]
    for text in text_candidates:
        for kw in KEYWORDS:
            if kw in text:
                q = text.replace(kw, "____")
                return {"q": q, "ans": kw, "source": "新华网"}
    return None

def fetch_one_feed(url, seen):
    out = []
    try:
        feed = feedparser.parse(url)
        for entry in feed.entries:
            title = entry.get("title", "").strip()
            if not title or title in seen:
                continue
            summary = entry.get("summary", "").strip()
            item = make_blank(title, summary)
            if item:
                out.append({"item": item, "title": title})
                seen.add(title)
            if len(out) >= MAX_ITEMS:
                break
    except Exception as e:
        print(f"抓取异常：{e}")
    return out

def main():
    OUT_PATH.parent.mkdir(parents=True, exist_ok=True)
    seen = load_seen()
    collected = []
    new_titles = []

    for url in FEED_URLS:
        batch = fetch_one_feed(url, seen)
        for b in batch:
            collected.append(b["item"])
            new_titles.append(b["title"])
        if len(collected) >= MAX_ITEMS:
            collected = collected[:MAX_ITEMS]
            break

    if collected:
        with OUT_PATH.open("w", encoding="utf-8") as f:
            json.dump(collected, f, ensure_ascii=False, indent=2)
        save_seen(seen)
        print("✅ 更新成功，新增：", new_titles)
    else:
        if OUT_PATH.exists():
            print("⚠️ 没有抓到新时政，保留旧 news.json")
        else:
            fallback = [
                {"q": "我国坚持____为中心的发展思想。", "ans": "人民", "source": "兜底"},
                {"q": "新发展理念是创新、协调、绿色、开放、____。", "ans": "共享", "source": "兜底"}
            ]
            with OUT_PATH.open("w", encoding="utf-8") as f:
                json.dump(fallback, f, ensure_ascii=False, indent=2)
            save_seen(seen)
            print("⚠️ 无历史文件，写入兜底时政")

if __name__ == "__main__":
    main()
