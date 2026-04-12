# IoT 摄像头数据可视化

<script>
// ✅ 已经帮你填好正确的OBS地址，直接用！
const OBS_URL = "https://iotda-camera-data.obs.cn-south-1.myhuaweicloud.com/camera_data";

async function loadData() {
  try {
    // 强制不缓存，每次拉最新数据
    let res = await fetch(OBS_URL + "?t=" + Date.now(), { cache: "no-store" });
    if (!res.ok) throw new Error(`请求失败: ${res.status}`);
    
    let text = await res.text();
    // 按行拆分，过滤空行，解析为JSON数组
    let lines = text.trim().split("\n").filter(line => line.trim());
    let records = lines.map(line => JSON.parse(line));

    // 提取物模型属性
    let list = records.map(item => {
      let prop = item.notify_data.body.services[0].properties;
      return {
        stream_id: prop.stream_id,
        count: prop.latest_bike_count,
        status: prop.stream_status,
        time: prop.current_time
      };
    });

    // 最新数据放最上面
    list = list.reverse();

    // 渲染表格
    let html = `<table border='1' cellpadding='8' style='width:100%;text-align:left;border-collapse:collapse;'>
      <tr style='background:#2d2d2d;color:#fff;'>
        <th>摄像头地点</th>
        <th>共享单车数量</th>
        <th>视频流状态</th>
        <th>上报时间</th>
      </tr>`;

    list.forEach(item => {
      html += `
      <tr>
        <td>${item.stream_id}</td>
        <td>${item.count}</td>
        <td>${item.status}</td>
        <td>${item.time}</td>
      </tr>`;
    });
    html += "</table>";

    document.getElementById("result").innerHTML = html;
  } catch (e) {
    document.getElementById("result").innerHTML = `<p style="color:red;">加载失败：${e.message}</p>`;
    console.error(e);
  }
}

// 页面加载自动执行，5秒自动刷新
window.onload = () => {
  loadData();
  setInterval(loadData, 5000);
};
</script>

<div id="result" style="margin-top:20px;">正在加载数据...</div>