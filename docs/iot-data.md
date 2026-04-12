# IoT 数据展示

<link rel="stylesheet" href="https://cdn.bootcdn.net/ajax/libs/font-awesome/6.4.0/css/all.min.css">

<style>
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 10px;
}
.top-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}
.refresh-btn {
    background: #42b983;
    color: white;
    border: none;
    padding: 10px 16px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 14px;
    display: flex;
    align-items: center;
    gap: 6px;
}
.refresh-btn:hover {
    background: #359469;
}
.card {
    background: #fff;
    border-radius: 16px;
    padding: 24px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.08);
}
table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 10px;
}
th {
    background: #f5f7fa;
    padding: 12px;
    text-align: left;
    font-weight: bold;
}
td {
    padding: 12px;
    border-bottom: 1px solid #f0f0f0;
}
.status-ok {
    color: #42b983;
}
.status-warn {
    color: #f56c6c;
}
.loading {
    color: #666;
    padding: 10px 0;
}
.last-update {
    font-size: 12px;
    color: #666;
    margin-top: 10px;
}
</style>

<div class="container">
    <div class="top-bar">
        <h2>🚲 实时共享单车数据</h2>
        <button id="refreshBtn" class="refresh-btn">
            <i class="fas fa-sync-alt"></i> 点击刷新数据
        </button>
    </div>

    <div class="card">
        <div id="lastUpdate" class="last-update"></div>
        <div id="tableContainer">正在读取本地数据...</div>
    </div>
</div>

<script>
const OBS_URL = "https://iotda-camera-data.obs.cn-south-1.myhuaweicloud.com/camera_data";

// 打开页面 → 优先显示本地保存的上次数据
window.onload = () => {
    loadLocalData();
    document.getElementById("refreshBtn").addEventListener("click", fetchNewData);
};

// 显示本地缓存
function loadLocalData() {
    const local = localStorage.getItem("lastIotData");
    const lastTime = localStorage.getItem("lastIotDataTime");

    const tableContainer = document.getElementById("tableContainer");
    const timeEl = document.getElementById("lastUpdate");

    if (local) {
        renderTable(JSON.parse(local));
        timeEl.innerText = "上次更新：" + lastTime;
    } else {
        tableContainer.innerHTML = "<div class='loading'>暂无历史数据，请点击右上角刷新</div>";
        timeEl.innerText = "";
    }
}

// 手动点击 → 才去拉取新数据
async function fetchNewData() {
    const btn = document.getElementById("refreshBtn");
    const originalText = btn.innerHTML;
    btn.disabled = true;
    btn.innerHTML = "<i class='fas fa-spinner fa-spin'></i> 刷新中...";

    try {
        const res = await fetch(OBS_URL + "?t=" + Date.now(), { cache: "no-store", mode: "cors" });
        const text = await res.text();
        const lines = text.trim().split("\n").filter(l => l);
        const records = lines.map(line => JSON.parse(line));

        // 取最新10条
        const list = records.slice(-10).reverse().map(item => {
            const p = item.notify_data.body.services[0].properties;
            return {
                location: p.stream_id || "未知",
                count: p.latest_bike_count || 0,
                status: p.stream_status || "正常",
                time: p.current_time || ""
            };
        });

        // 保存到本地
        localStorage.setItem("lastIotData", JSON.stringify(list));
        localStorage.setItem("lastIotDataTime", new Date().toLocaleString());

        renderTable(list);
        document.getElementById("lastUpdate").innerText = "✅ 已更新：" + new Date().toLocaleString();
    } catch (e) {
        document.getElementById("tableContainer").innerHTML = `<div style='color:red'>刷新失败：${e.message}</div>`;
    } finally {
        btn.disabled = false;
        btn.innerHTML = originalText;
    }
}

// 渲染表格
function renderTable(list) {
    const html = `
    <table>
        <tr>
            <th>监控位置</th>
            <th>共享单车数量</th>
            <th>状态</th>
            <th>上报时间</th>
        </tr>
        ${list.map(item => `
        <tr>
            <td>${item.location}</td>
            <td>${item.count}</td>
            <td class='${item.status === "正常" ? "status-ok" : "status-warn"}'>${item.status}</td>
            <td>${item.time}</td>
        </tr>`).join("")}
    </table>`;
    document.getElementById("tableContainer").innerHTML = html;
}
</script>