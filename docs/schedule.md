# 共享单车智能调度建议

<link rel="stylesheet" href="https://cdn.bootcdn.net/ajax/libs/font-awesome/6.4.0/css/all.min.css">

<style>
.container { max-width: 1000px; margin: 0 auto; padding: 10px; }
.card {
    background: #ffffff;
    border-radius: 16px;
    padding: 24px;
    margin-bottom: 20px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.08);
    border-left: 5px solid #42b983;
}
.card.warn { border-left: 5px solid #f56c6c; background: #fffafa; }
.card-title {
    font-size: 20px;
    font-weight: bold;
    margin-bottom: 16px;
    color: #333;
    display: flex;
    align-items: center;
    gap: 8px;
}
.info-row {
    display: flex;
    justify-content: space-between;
    padding: 12px 0;
    font-size: 15px;
    border-bottom: 1px solid #f0f0f0;
}
.info-row:last-child { border-bottom: none; }
.suggest-text {
    font-size: 18px;
    font-weight: bold;
    padding: 12px;
    border-radius: 8px;
    text-align: center;
    margin-top: 10px;
}
.suggest-normal { background: #e6f7ef; color: #27a957; }
.suggest-warning { background: #fee; color: #f56c6c; }
.history-item {
    background: #f9f9f9;
    border-radius: 10px;
    padding: 14px;
    margin-bottom: 10px;
    border-left: 3px solid #ccc;
}
.history-item.warn { border-left: 3px solid #f56c6c; background: #fff5f5; }
.history-time { font-size: 12px; color: #666; margin-bottom: 4px; }
.history-loc { font-weight: bold; margin-bottom: 4px; }
.history-suggest { font-size: 14px; font-weight: bold; }
.error-text { color: #f56c6c; font-weight: bold; padding: 10px; }
</style>

<div class="container">
    <div id="mainCard" class="card">
        <div class="card-title">
            <i class="fas fa-bicycle"></i> 当前调度建议
        </div>
        <div id="currentInfo">加载中...</div>
    </div>

    <div class="card">
        <div class="card-title">
            <i class="fas fa-history"></i> 历史调度建议记录
        </div>
        <div id="historyList">加载历史记录...</div>
    </div>
</div>

<script>
// ✅ 正确OBS地址（直接用，无需修改）
const OBS_URL = "https://iotda-camera-data.obs.cn-south-1.myhuaweicloud.com/camera_data";
const MAX_HISTORY = 10;
let suggestionHistory = JSON.parse(localStorage.getItem("bikeSuggestHistory") || "[]");

// 调度规则（已修复变量冲突）
function getSuggestion(location, count, now) {
    let h = now.getHours();
    let suggestStr = "✅ 数量充足";
    let type = "normal";

    // 教学楼：12点、18点前夕（11:00-12:00、17:00-18:00）
    if (location.includes("教学楼")) {
        if (h === 11 || h === 17) {
            if (count < 50) {
                suggestStr = "🚨 数量不足，建议紧急调度";
                type = "warning";
            }
        }
    }

    // 饭堂/宿舍：8:30、10:30、14:30、16:30前夕（对应整点-半点）
    if (location.includes("饭堂") || location.includes("宿舍")) {
        if (h === 8 || h === 10 || h === 14 || h === 16) {
            if (count < 40) {
                suggestStr = "🚨 数量不足，建议紧急调度";
                type = "warning";
            }
        }
    }

    return { suggestStr, type };
}

// 保存历史
function saveHistory(location, count, suggestStr, type) {
    const now = new Date();
    const item = {
        time: now.toLocaleString(),
        location,
        count,
        suggestStr,
        type
    };
    suggestionHistory.unshift(item);
    if (suggestionHistory.length > MAX_HISTORY) {
        suggestionHistory = suggestionHistory.slice(0, MAX_HISTORY);
    }
    localStorage.setItem("bikeSuggestHistory", JSON.stringify(suggestionHistory));
}

// 渲染历史
function renderHistory() {
    const list = document.getElementById("historyList");
    if (suggestionHistory.length === 0) {
        list.innerHTML = "<div style='color:#666'>暂无历史记录</div>";
        return;
    }
    let html = "";
    suggestionHistory.forEach(item => {
        const cls = item.type === "warning" ? "warn" : "";
        const color = item.type === "warning" ? "#f56c6c" : "#27a957";
        html += `
        <div class="history-item ${cls}">
            <div class="history-time"><i class="fas fa-clock"></i> ${item.time}</div>
            <div class="history-loc"><i class="fas fa-map-marker-alt"></i> ${item.location}</div>
            <div>数量：${item.count} 台</div>
            <div class="history-suggest" style="color:${color}">${item.suggestStr}</div>
        </div>`;
    });
    list.innerHTML = html;
}

// 核心加载函数（已修复所有变量冲突，增强错误捕获）
async function loadData() {
    const currentInfo = document.getElementById("currentInfo");
    const mainCard = document.getElementById("mainCard");

    try {
        console.log("正在请求OBS数据...");
        // 强制不缓存，兼容所有浏览器
        const res = await fetch(`${OBS_URL}?t=${Date.now()}`, {
            method: "GET",
            cache: "no-store",
            mode: "cors"
        });

        if (!res.ok) {
            throw new Error(`OBS请求失败，状态码：${res.status}`);
        }

        const resText = await res.text();
        console.log("OBS数据获取成功，长度：", resText.length);

        // 解析多行JSON
        const lines = resText.trim().split("\n").filter(l => l.trim());
        if (lines.length === 0) throw new Error("OBS文件为空");

        const records = lines.map(line => JSON.parse(line));
        const latest = records[records.length - 1];
        const prop = latest.notify_data.body.services[0].properties;

        const loc = prop.stream_id || "未知位置";
        const count = Number(prop.latest_bike_count) || 0;
        const now = new Date();
        const { suggestStr, type } = getSuggestion(loc, count, now);

        // 渲染主卡片
        mainCard.className = type === "warning" ? "card warn" : "card";
        currentInfo.innerHTML = `
            <div class="info-row">
                <span>当前时间</span>
                <span>${now.toLocaleString()}</span>
            </div>
            <div class="info-row">
                <span>监控位置</span>
                <span>${loc}</span>
            </div>
            <div class="info-row">
                <span>共享单车数量</span>
                <span>${count} 台</span>
            </div>
            <div class="suggest-text ${type === 'warning' ? 'suggest-warning' : 'suggest-normal'}">
                ${suggestStr}
            </div>
        `;

        // 保存历史
        saveHistory(loc, count, suggestStr, type);
        renderHistory();
        console.log("页面渲染完成");

    } catch (e) {
        console.error("加载失败详情：", e);
        currentInfo.innerHTML = `
            <div class="error-text">
                <i class="fas fa-exclamation-triangle"></i> 加载失败：${e.message}
                <br>请检查：1. OBS跨域配置 2. 文件权限 3. 网络连接
            </div>
        `;
        mainCard.className = "card warn";
    }
}

// 页面加载 + 自动刷新
window.onload = () => {
    renderHistory(); // 先渲染历史，再加载新数据
    loadData();
    setInterval(loadData, 10000); // 10秒刷新
};
</script>