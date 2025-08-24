index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Forex Candle Generator</title>
  <script src="https://cdn.jsdelivr.net/npm/apexcharts"></script>
  <style>
    body { background:#111; color:white; font-family:Arial; text-align:center; }
    #controls { margin:20px; }
    select, button { padding:6px 12px; font-size:16px; border-radius:6px; margin:5px; }
    #chart { max-width:1000px; margin:20px auto; }
  </style>
</head>
<body>
  <h2>📈 Simulated Forex Candle Generator</h2>
  <div id="controls">
    <label for="timeframe">Timeframe: </label>
    <select id="timeframe">
      <option value="1m">1 Minute</option>
      <option value="5m">5 Minute</option>
      <option value="15m">15 Minute</option>
      <option value="1h">1 Hour</option>
    </select>
    <button id="resetZoom">Reset Zoom</button>
  </div>

  <div id="chart"></div>

  <script>
    let currentPrice = 3331.99;  
    let lastTime = new Date();  // start from now

    // Storage for candles
    let data1m = [], data5m = [], data15m = [], data1h = [];
    let buffer5m = [], buffer15m = [], buffer1h = [];

    // Chart setup with zoom + pan enabled
    let options = {
      chart: { 
        type:'candlestick', 
        height:500, 
        background:'#222', 
        foreColor:'white',
        toolbar: { show:true, tools:{ zoom:true, zoomin:true, zoomout:true, pan:true, reset:true } },
        zoom: { enabled:true },
      },
      series: [{ data: [] }],
      title: { text:'Candlestick Chart', align:'left', style:{color:'white'} },
      xaxis: { type:'datetime' },
      plotOptions:{ candlestick:{ colors:{ upward:'#26a69a', downward:'#ef5350' } } }
    };
    let chart = new ApexCharts(document.querySelector("#chart"), options);
    chart.render();

    // Generate random candle
    function generateCandle() {
      let open = currentPrice;
      let change = (Math.random() - 0.5) * 1; // random move
      let close = open + change;
      let high = Math.max(open, close) + Math.random()*0.5;
      let low = Math.min(open, close) - Math.random()*0.5;
      lastTime = new Date(lastTime.getTime() + 60000); // +1 min
      currentPrice = close;
      return { x:lastTime, y:[open, high, low, close] };
    }

    // Aggregate smaller candles into bigger
    function aggregate(candles){
      let open = candles[0].y[0];
      let close = candles[candles.length-1].y[3];
      let high = Math.max(...candles.map(c=>c.y[1]));
      let low = Math.min(...candles.map(c=>c.y[2]));
      return { x:candles[candles.length-1].x, y:[open,high,low,close] };
    }

    // Update candles every second
    setInterval(()=>{
      let c = generateCandle();

      // 1m
      data1m.push(c);
      if(data1m.length>500) data1m.shift();

      // collect for higher TFs
      buffer5m.push(c);
      buffer15m.push(c);
      buffer1h.push(c);

      if(buffer5m.length===5){
        data5m.push(aggregate(buffer5m));
        if(data5m.length>500) data5m.shift();
        buffer5m=[];
      }
      if(buffer15m.length===15){
        data15m.push(aggregate(buffer15m));
        if(data15m.length>500) data15m.shift();
        buffer15m=[];
      }
      if(buffer1h.length===60){
        data1h.push(aggregate(buffer1h));
        if(data1h.length>500) data1h.shift();
        buffer1h=[];
      }

      updateChart();
    },1000);

    // Update chart according to selected timeframe
    function updateChart(){
      let tf = document.getElementById("timeframe").value;
      let data = [];
      if(tf==="1m") data=data1m;
      if(tf==="5m") data=data5m;
      if(tf==="15m") data=data15m;
      if(tf==="1h") data=data1h;
      chart.updateSeries([{ data: data }]);
    }

    // Dropdown switch
    document.getElementById("timeframe").addEventListener("change", updateChart);

    // Reset zoom button
    document.getElementById("resetZoom").addEventListener("click", ()=>chart.resetSeries());
  </script>
</body>
</html>
