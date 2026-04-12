# IoT 摄像头数据可视化

<script>
// 1. 把这里换成你自己的 OBS 文件地址
const OBS_URL = "https://camera_data.obs.cn-south-1.myhuaweicloud.com/camera_data.txt";

async function loadData() {
  try {
    // 强制不缓存，每次拿最新
    let res = await fetch(OBS_URL + "?t=" + Date.now());
    let text = await res.text();

    // 按行拆分 → 转成 JSON 数组
    let lines = text.trim().split("\n").filter(line => line);
    let records = lines.map(line => JSON.parse(line));

    // 提取所有有效数据
    let list = records.map(item => {
      let prop = item.notify_data.body.services[0].properties;
      return {
        stream_id: prop.stream_id,
        count: prop.latest_bike_count,
        status: prop.stream_status,
        time: prop.current_time
      };
    });

    // 按时间倒序，最新放最上面
    list = list.reverse();

    // 渲染表格
    let html = `<table border='1' cellpadding='6' style='width:100%;text-align:left'>
      <tr><th>摄像头ID</th><th>单车数量</th><th>状态</th><th>时间</th></tr>`;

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
    document.getElementById("result").innerHTML = "加载失败：" + e.message;
    console.error(e);
  }
}

// 页面加载就执行
window.onload = loadData;
</script>

<div id="result" style="margin-top:20px;">加载中...</div>