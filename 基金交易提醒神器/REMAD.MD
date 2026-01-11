# 一、烧录固件

### 1、安装python

下载地址：https://www.python.org/

### 2、安装ESP32的usb驱动：esp32usbDriver

下载地址：https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads

选[CP210x VCP Windows](https://www.silabs.com/documents/public/software/CP210x_VCP_Windows.zip)

USB线要插在右边的USB接口

### 3、安装thonny.exe

下载地址：https://thonny.org/

点击【运行】下面的——》【配置解析器】菜单

Thonny应该使用哪种解释器来运行您的代码？

选【MicorPython(ESP32)】

端口或WebREPL

选【USB Single Serial @ COM5】



### 4、打开esptool-v4.8.1-win64

下载地址：

https://github.com/espressif/esptool/releases

在Assets里

### 烧录固件：

1.先按boot键不松手，再按rst键，再松res键，最后松boot键

2.把固件文件GENERIC_S3-20220618-v1.19.1.bin复制到esptool-windows-amd64文件夹中

3.在该目录下输入cmd

1清除数据，记得改端口：

```
esptool --chip esp32s3 --port COM5 erase_flash
```

![image-20260110223533740](C:\Users\18529\AppData\Roaming\Typora\typora-user-images\image-20260110223533740.png)

2烧录固件，记得改窗口

```
esptool --chip esp32s3 --port COM5 write_flash -z 0x0000 GENERIC_S3-20220618-v1.19.1.bin
```

![image-20260110224218801](C:\Users\18529\AppData\Roaming\Typora\typora-user-images\image-20260110224218801.png)

固件下载地址

https://micropython.org/download/ESP32_GENERIC_S3

烧录

![image-20260110230054364](C:\Users\18529\AppData\Roaming\Typora\typora-user-images\image-20260110230054364.png)

烧录成功

![image-20260110230303372](C:\Users\18529\AppData\Roaming\Typora\typora-user-images\image-20260110230303372.png)





接线

led长脚为正

硬件 ESP32引脚 连接方式 绿色LED GPIO4 绿色LED长脚 → 串联220Ω电阻 → GPIO4 → 绿色LED短脚 → GND 红色LED GPIO5 红色LED长脚 → 串联220Ω电阻 → GPIO5 → 红色LED短脚 → GND

连接注意事项 ：

- LED的长脚是正极（+），短脚是负极（-）
- 电阻必须串联在LED和GPIO引脚之间，或LED和GND之间
- 确保连接牢固，避免接触不良

### boot.py

代码：

```python
import network
import time
import machine
import urequests
import ujson
import usocket as socket
import gc

# LED引脚定义
LED_GREEN = machine.Pin(4, machine.Pin.OUT)  # 左侧绿色灯（使用引脚4）
LED_RED = machine.Pin(5, machine.Pin.OUT)   # 右侧红色灯（使用引脚5）

# 状态指示引脚
STATUS_POWER = machine.Pin(3, machine.Pin.OUT)  # 引脚3：通电常亮，指示开机
STATUS_WIFI = machine.Pin(13, machine.Pin.OUT)   # 引脚13：WiFi连接状态，闪烁

# 配置文件路径
CONFIG_FILE = 'config.json'

# 默认配置
DEFAULT_CONFIG = {
    'wifi': {
        'ssid': '401',
        'password': '123456789'
    },
    'indices': [
        {'name': '中证500', 'code': '000905', 'threshold_up': 2.0, 'threshold_down': -2.0}
    ],
    'update_interval': 60  # 秒
}

# 全局变量
last_pct_change = None  # 上次获取的涨跌幅数据
last_fetch_time = 0      # 上次爬取时间

# 读取配置
def read_config():
    try:
        with open(CONFIG_FILE, 'r') as f:
            return ujson.load(f)
    except Exception as e:
        print('Config file not found, using default config')
        return DEFAULT_CONFIG

# 写入配置
def write_config(config):
    with open(CONFIG_FILE, 'w') as f:
        ujson.dump(config, f)

# 连接WiFi，增强错误处理和状态管理
def connect_wifi(ssid, password):
    try:
        # 确保WiFi模块处于正确状态
        wlan = network.WLAN(network.STA_IF)
        
        # 先断开之前的连接（如果有）
        wlan.active(False)
        time.sleep(0.5)  # 等待状态切换
        
        # 激活WiFi模块
        wlan.active(True)
        time.sleep(0.5)  # 等待模块激活
        
        # 确保没有其他连接
        if wlan.isconnected():
            wlan.disconnect()
            time.sleep(0.5)
        
        print(f'Connecting to WiFi: {ssid}...')
        
        # 尝试连接
        wlan.connect(ssid, password)
        
        # 等待连接，最多尝试20次
        for i in range(20):
            if wlan.isconnected():
                print('WiFi connected:', wlan.ifconfig())
                return True
            print(f'Connecting... {i+1}/20')
            time.sleep(1)
        
        # 连接失败，关闭WiFi模块
        wlan.active(False)
        print('WiFi connection failed after 20 attempts')
        return False
        
    except Exception as e:
        print('WiFi connection error:', e)
        # 确保WiFi模块处于安全状态
        try:
            wlan = network.WLAN(network.STA_IF)
            wlan.active(False)
        except:
            pass
        return False

# 获取当前时间的时分，返回元组(hour, minute)
def get_current_time():
    # 假设设备已同步时间，否则需要NTP同步
    current_time = time.localtime()
    return current_time[3], current_time[4]  # (hour, minute)

# 判断是否在交易日的9:30-15:00之间
def is_trading_time():
    hour, minute = get_current_time()
    # 判断是否在9:30到15:00之间
    if 9 <= hour < 15:
        if hour == 9 and minute < 30:
            return False
        return True
    return False

# 检查数据是否需要更新（考虑非交易时间使用上次数据）
def need_update():
    global last_fetch_time
    current_time = time.time()
    
    # 如果距离上次更新超过24小时，强制更新（无论是否交易时间）
    if current_time - last_fetch_time >= 24 * 60 * 60:
        return True
        
    # 检查是否在交易时间内
    if not is_trading_time():
        return False
    
    # 检查是否超过15分钟未更新
    if current_time - last_fetch_time >= 15 * 60:
        return True
    
    return False

# 获取指数数据，极致优化内存使用，专为MicroPython设计
def get_index_data(code):
    global last_fetch_time
    
    # 只使用东方财富API，它更可靠，适合MicroPython
    # 添加直接包含涨跌幅的字段（f3=涨跌幅，f4=涨跌额，f2=最新价，f60=昨收，f152=今开）
    eastmoney_url = 'http://push2.eastmoney.com/api/qt/stock/get?secid=1.' + code + '&fields=f2,f3,f4,f43,f44,f60'
    
    try:
        print('Fetching from eastmoney API...')
        print('URL:', eastmoney_url)
        
        # 发送HTTP请求，使用try-except捕获所有异常
        response = urequests.get(eastmoney_url)
        
        print('Response received, status:', response.status_code)
        
        # MicroPython urequests兼容处理：先获取原始字节，再解码
        # 避免直接使用response.text可能导致的UnicodeError
        try:
            # 优先尝试使用response.text（部分MicroPython版本支持）
            data_str = response.text
        except Exception as e:
            print('Warning: response.text failed, trying alternative method:', e)
            # 备选方案：使用原始字节流
            try:
                # 注意：MicroPython urequests没有read()方法，直接访问raw数据
                # 这里使用try-except处理不同MicroPython版本的差异
                raw_data = response.raw.read() if hasattr(response.raw, 'read') else response.raw
                data_str = raw_data.decode('utf-8', errors='ignore')
            except Exception as e2:
                print('Error: Failed to read response:', e2)
                data_str = ''
        
        # 关闭响应连接
        try:
            response.close()
        except:
            pass
        
        print('Response sample:', data_str[:100], '...')
        
        # 使用字符串查找直接提取数值，不依赖ujson库
        
        # 1. 优先尝试直接获取涨跌幅字段f3（这是API直接返回的涨跌幅）
        f3_start = data_str.find('"f3":')
        if f3_start != -1:
            f3_value_start = f3_start + 5  # 跳过"f3":  (包含引号和冒号，共5个字符)
            f3_value_end = data_str.find(',', f3_value_start)
            if f3_value_end == -1:
                f3_value_end = data_str.find('}', f3_value_start)
            f3_str = data_str[f3_value_start:f3_value_end].strip()
            print('Extracted direct pct change - f3:', f3_str)
            
            try:
                pct = float(f3_str)
                print('Success! Direct pct change: %.2f%%' % pct)
                last_fetch_time = time.time()
                return pct
            except ValueError as e:
                print('Float conversion error for f3:', str(e))
        
        # 2. 尝试使用f43（当前价）和f60（昨收）计算涨跌幅
        f43_start = data_str.find('"f43":')
        f60_start = data_str.find('"f60":')
        if f43_start != -1 and f60_start != -1:
            # 提取f43（当前价）
            f43_value_start = f43_start + 6  # 跳过"f43":
            f43_value_end = data_str.find(',', f43_value_start)
            if f43_value_end == -1:
                f43_value_end = data_str.find('}', f43_value_start)
            f43_str = data_str[f43_value_start:f43_value_end].strip()
            
            # 提取f60（昨收）
            f60_value_start = f60_start + 6  # 跳过"f60":
            f60_value_end = data_str.find(',', f60_value_start)
            if f60_value_end == -1:
                f60_value_end = data_str.find('}', f60_value_start)
            f60_str = data_str[f60_value_start:f60_value_end].strip()
            
            print('Extracted values - f43 (current):', f43_str, 'f60 (prev close):', f60_str)
            
            try:
                # 东方财富API返回的数值需要除以100
                current = float(f43_str) / 100
                prev_close = float(f60_str) / 100
                
                print('Processed values - Current:', current, 'Prev close:', prev_close)
                
                if prev_close > 0:
                    pct = (current - prev_close) / prev_close * 100
                    print('Success! Calculated pct change: %.2f%%' % pct)
                    last_fetch_time = time.time()
                    return pct
                else:
                    print('Prev close is zero!')
            except ValueError as e:
                print('Float conversion error for f43/f60:', str(e))
        
        # 3. 如果上述方法都失败，尝试使用f43和f44作为最后选项
        f43_start = data_str.find('"f43":')
        f44_start = data_str.find('"f44":')
        if f43_start != -1 and f44_start != -1:
            # 提取f43的值
            f43_value_start = f43_start + 6  # 跳过"f43":
            f43_value_end = data_str.find(',', f43_value_start)
            if f43_value_end == -1:
                f43_value_end = data_str.find('}', f43_value_start)
            f43_str = data_str[f43_value_start:f43_value_end].strip()
            
            # 提取f44的值
            f44_value_start = f44_start + 6  # 跳过"f44":
            f44_value_end = data_str.find(',', f44_value_start)
            if f44_value_end == -1:
                f44_value_end = data_str.find('}', f44_value_start)
            f44_str = data_str[f44_value_start:f44_value_end].strip()
            
            print('Extracted values - f43:', f43_str, 'f44:', f44_str)
            
            try:
                # 东方财富API返回的数值需要除以100
                value1 = float(f43_str) / 100
                value2 = float(f44_str) / 100
                
                print('Processed values - value1:', value1, 'value2:', value2)
                
                # 计算两种可能的涨跌幅
                if value2 > 0:
                    pct1 = (value1 - value2) / value2 * 100
                    pct2 = (value2 - value1) / value1 * 100
                    
                    print('Possible results - pct1:', pct1, 'pct2:', pct2)
                    
                    # 选择更合理的结果
                    if abs(pct1) < 10:
                        pct = pct1
                    elif abs(pct2) < 10:
                        pct = pct2
                    else:
                        pct = pct1
                    
                    print('Success! Fallback pct change: %.2f%%' % pct)
                    last_fetch_time = time.time()
                    return pct
                else:
                    print('Division by zero!')
            except ValueError as e:
                print('Float conversion error for f43/f44:', str(e))
        
        # 如果所有方法都失败
        print('Could not extract pct change from any fields')
            
    except Exception as e:
        print('Eastmoney API error:', type(e).__name__, ':', str(e))
        # 释放资源
        try:
            response.close()
        except:
            pass
    
    print('All sources failed')
    # 显式释放内存
    gc.collect()
    return None

# 所有灯亮3秒自检
def self_test():
    print('Starting self-test...')
    # 所有灯亮起
    STATUS_POWER.on()
    STATUS_WIFI.on()
    LED_GREEN.on()
    LED_RED.on()
    # 持续3秒
    time.sleep(3)
    # 除电源灯外，其他灯熄灭
    STATUS_WIFI.off()
    LED_GREEN.off()
    LED_RED.off()
    print('Self-test completed')

# 控制LED闪烁
def blink_led(pin, duration=0.5):
    """让指定引脚闪烁一次"""
    pin.on()
    time.sleep(duration)
    pin.off()
    time.sleep(duration)

# 控制指数LED灯（闪烁效果）
def control_index_leds(pct_change):
    """根据涨跌幅控制红灯和绿灯的闪烁"""
    if pct_change is not None:
        if pct_change > 2.0:
            # 涨幅超过2%，红灯闪烁
            blink_led(LED_RED)
            LED_GREEN.off()
        elif pct_change < -2.0:
            # 跌幅超过2%，绿灯闪烁
            blink_led(LED_GREEN)
            LED_RED.off()
        else:
            # 不满足条件，灯灭
            LED_GREEN.off()
            LED_RED.off()
    else:
        # 数据获取失败，灯灭
        LED_GREEN.off()
        LED_RED.off()

# 简化的网页服务器处理函数
def handle_request(client):
    try:
        # 设置超时，避免阻塞
        client.settimeout(5.0)
        
        # 接收请求
        request = client.recv(1024)
        request = request.decode('utf-8')
        print('Request:', request[:100], '...')
        
        # 确保配置文件存在
        try:
            config = read_config()
        except Exception as e:
            print('Error reading config:', e)
            config = DEFAULT_CONFIG
        
        # 生成更友好的HTML页面，支持添加单个指数
        html = """<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>指数监控配置</title>
    <style>
        body { font-family: Arial; margin: 20px; }
        .container { max-width: 600px; margin: 0 auto; }
        h1 { color: #333; }
        h2 { color: #555; margin-top: 30px; }
        .form-group { margin: 15px 0; }
        input[type=text], input[type=password], input[type=number] {
            width: 100%; padding: 8px; box-sizing: border-box; margin: 5px 0;
        }
        input[type=submit] {
            background-color: #4CAF50; color: white; padding: 10px 20px; border: none; cursor: pointer;
        }
        input[type=submit]:hover { background-color: #45a049; }
        .btn-delete { background-color: #f44336; }
        .btn-delete:hover { background-color: #da190b; }
        .index-item { background-color: #f9f9f9; padding: 15px; margin: 10px 0; border: 1px solid #ddd; }
        .success { color: green; margin: 10px 0; }
    </style>
</head>
<body>
    <div class="container">
        <h1>指数监控配置</h1>
        
        <!-- WiFi配置 -->
        <h2>WiFi配置</h2>
        <form method="POST">
            <div class="form-group">
                <label>SSID:</label><br>
                <input type="text" name="ssid" value="">
            </div>
            <div class="form-group">
                <label>Password:</label><br>
                <input type="password" name="password" value="">
            </div>
            <div class="form-group">
                <input type="submit" name="save_wifi" value="保存WiFi配置">
            </div>
        </form>
        
        <!-- 添加指数 -->
        <h2>添加指数</h2>
        <form method="POST">
            <div class="form-group">
                <label>指数名称:</label><br>
                <input type="text" name="index_name" placeholder="例如: 中证500" required>
            </div>
            <div class="form-group">
                <label>指数代码:</label><br>
                <input type="text" name="index_code" placeholder="例如: 000905" required>
            </div>
            <div class="form-group">
                <label>上涨阈值 (%):</label><br>
                <input type="number" name="threshold_up" step="0.1" value="2.0" required>
            </div>
            <div class="form-group">
                <label>下跌阈值 (%):</label><br>
                <input type="number" name="threshold_down" step="0.1" value="-2.0" required>
            </div>
            <div class="form-group">
                <input type="submit" name="add_index" value="添加指数">
            </div>
        </form>
        
        <!-- 当前指数列表 -->
        <h2>当前配置的指数</h2>
        {{indices_list}}
        
        <!-- 删除指数表单 -->
        <form method="POST" style="display: inline;">
            <input type="hidden" name="delete_index" value="">
        </form>
    </div>
</body>
</html>"""
        
        # 手动替换WiFi配置
        html = html.replace('value=""', 'value="' + config['wifi']['ssid'] + '"', 1)  # 替换SSID
        html = html.replace('value=""', 'value="' + config['wifi']['password'] + '"', 1)  # 替换密码
        
        # 生成当前指数列表
        indices_list = ''
        if config['indices']:
            for idx in config['indices']:
                indices_list += f"""
                <div class="index-item">
                    <strong>{idx['name']}</strong> (代码: {idx['code']})<br>
                    上涨阈值: {idx['threshold_up']}% | 下跌阈值: {idx['threshold_down']}%
                    <form method="POST" style="display: inline; margin-left: 10px;">
                        <input type="hidden" name="delete_index" value="{idx['code']}">
                        <input type="submit" value="删除" class="btn-delete">
                    </form>
                </div>
                """
        else:
            indices_list = '<p style="color: #888;">暂无配置的指数</p>'
        
        # 替换指数列表
        html = html.replace('{{indices_list}}', indices_list)
        
        # 处理POST请求
        if request.startswith('POST'):
            print('Processing POST request...')
            # 解析POST数据
            start = request.find('\r\n\r\n') + 4
            if start > 4:
                post_data = request[start:]
                print('POST data:', post_data)
                
                # 解析表单数据
                form_data = {}
                for pair in post_data.split('&'):
                    if '=' in pair:
                        key, value = pair.split('=', 1)
                        form_data[key] = value.replace('+', ' ')
                
                print('Form data:', form_data)
                
                # 处理WiFi保存
                if 'save_wifi' in form_data and 'ssid' in form_data and 'password' in form_data:
                    config['wifi']['ssid'] = form_data['ssid']
                    config['wifi']['password'] = form_data['password']
                    write_config(config)
                    # 添加成功信息
                    html = html.replace('</h2>', '<p class="success">WiFi配置保存成功！</p></h2>', 1)
                    
                # 处理添加指数
                elif 'add_index' in form_data and 'index_name' in form_data and 'index_code' in form_data:
                    # 检查是否已存在该指数
                    index_exists = any(idx['code'] == form_data['index_code'] for idx in config['indices'])
                    if not index_exists:
                        # 添加新指数
                        new_index = {
                            'name': form_data['index_name'],
                            'code': form_data['index_code'],
                            'threshold_up': float(form_data.get('threshold_up', '2.0')),
                            'threshold_down': float(form_data.get('threshold_down', '-2.0'))
                        }
                        config['indices'].append(new_index)
                        write_config(config)
                        # 添加成功信息
                        html = html.replace('</h2>', '<p class="success">指数添加成功！</p></h2>', 2)
                    else:
                        html = html.replace('</h2>', '<p class="success" style="color: red;">该指数已存在！</p></h2>', 2)
                    
                # 处理删除指数
                elif 'delete_index' in form_data and form_data['delete_index']:
                    index_code = form_data['delete_index']
                    # 过滤掉要删除的指数
                    config['indices'] = [idx for idx in config['indices'] if idx['code'] != index_code]
                    write_config(config)
                    # 重新生成指数列表
                    indices_list = ''
                    if config['indices']:
                        for idx in config['indices']:
                            indices_list += f"""
                            <div class="index-item">
                                <strong>{idx['name']}</strong> (代码: {idx['code']})<br>
                                上涨阈值: {idx['threshold_up']}% | 下跌阈值: {idx['threshold_down']}%
                                <form method="POST" style="display: inline; margin-left: 10px;">
                                    <input type="hidden" name="delete_index" value="{idx['code']}">
                                    <input type="submit" value="删除" class="btn-delete">
                                </form>
                            </div>
                            """
                    else:
                        indices_list = '<p style="color: #888;">暂无配置的指数</p>'
                    # 替换指数列表
                    html = html.replace('{{indices_list}}', indices_list)
                    html = html.replace('</h2>', '<p class="success">指数删除成功！</p></h2>', 3)
        
        # 返回HTML页面
        response = 'HTTP/1.1 200 OK\r\nContent-Type: text/html\r\nConnection: close\r\n\r\n' + html
        client.send(response.encode('utf-8'))
        
        client.close()
    except Exception as e:
        print('Error handling request:', e)
        # 发送详细的错误响应
        try:
            error_msg = 'Error: ' + str(e)
            response = 'HTTP/1.1 500 Internal Server Error\r\nContent-Type: text/plain\r\nConnection: close\r\n\r\n' + error_msg
            client.send(response.encode('utf-8'))
            client.close()
        except:
            pass

# 启动网页服务器
def start_web_server():
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    # 设置SO_REUSEADDR，允许端口重用
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.bind(('', 80))
    s.listen(5)
    # 设置超时，避免阻塞
    s.settimeout(1.0)
    print('Web server started on port 80')
    return s

# 主程序
def main():
    global last_pct_change
    
    # 1. 开机自检：所有灯亮3秒
    self_test()
    
    # 2. 电源灯常亮
    STATUS_POWER.on()
    print('Power on, STATUS_POWER (Pin3) is ON')
    
    # 3. 读取配置
    try:
        config = read_config()
    except Exception as e:
        print('Config file not found, creating default config...')
        config = DEFAULT_CONFIG
        write_config(config)
    
    # 4. 连接WiFi
    wifi_connected = False
    if config['wifi']['ssid'] and config['wifi']['password']:
        wifi_connected = connect_wifi(config['wifi']['ssid'], config['wifi']['password'])
        if not wifi_connected:
            # WiFi连接失败，启动AP模式
            ap = network.WLAN(network.AP_IF)
            ap.active(True)
            ap.config(essid='IndexMonitor', password='12345678', authmode=network.AUTH_WPA_WPA2_PSK)
            print('AP Mode started, SSID: IndexMonitor, Password: 12345678')
            print('Connect to the AP and visit http://192.168.4.1 to configure')
    else:
        # 无配置，启动AP模式
        ap = network.WLAN(network.AP_IF)
        ap.active(True)
        ap.config(essid='IndexMonitor', password='12345678', authmode=network.AUTH_WPA_WPA2_PSK)
        print('AP Mode started, SSID: IndexMonitor, Password: 12345678')
        print('Connect to the AP and visit http://192.168.4.1 to configure')
    
    # 5. 启动网页服务器
    server = start_web_server()
    
    # 6. 初始化数据
    for idx in config['indices']:
        last_pct_change = get_index_data(idx['code'])
        print(f"Initial data - {idx['name']} ({idx['code']}): {last_pct_change}%")
    
    # 7. 主循环
    while True:
        # 检查网页请求（非阻塞方式）
        request_handled = False
        for _ in range(5):  # 每次循环检查5次请求，提高响应速度
            try:
                client, addr = server.accept()
                print(f'New client connection from {addr}')
                handle_request(client)
                request_handled = True
                # 请求处理后回收内存
                gc.collect()
            except OSError as e:
                # 超时异常，继续循环
                if e.args[0] != 110:  # 110是超时错误，忽略
                    print('Server accept error:', e)
                break
            except Exception as e:
                print('Server error:', e)
                break
        
        # 8. 控制WiFi灯闪烁
        if wifi_connected:
            # WiFi连接成功，快速闪烁（但不要影响服务器响应）
            STATUS_WIFI.on()
            time.sleep(0.1)
            STATUS_WIFI.off()
        else:
            # WiFi未连接，慢速闪烁
            STATUS_WIFI.on()
            time.sleep(0.5)
            STATUS_WIFI.off()
            time.sleep(0.5)
        
        # 9. 更新指数数据（每15分钟一次，仅交易时间）
        if need_update():
            print('Updating index data...')
            # 回收内存
            print(f'Memory before: {gc.mem_free()} bytes')
            gc.collect()
            print(f'Memory after GC: {gc.mem_free()} bytes')
            
            # 获取所有指数数据
            for idx in config['indices']:
                last_pct_change = get_index_data(idx['code'])
                print(f"{idx['name']} ({idx['code']}): {last_pct_change}%")
            
            # 再次回收内存
            gc.collect()
            print(f'Memory after update: {gc.mem_free()} bytes')
        
        # 10. 控制指数LED灯（闪烁）
        if not request_handled:  # 只有在没有处理请求时才控制LED，避免影响服务器响应
            control_index_leds(last_pct_change)
            # 短暂延迟，避免循环过快
            time.sleep(0.1)

if __name__ == '__main__':
    main()
```







### 5、把typec插入到TTL的typec插口，让ESP32 S3 开发板进入下载模块

### 6、烧录asrpro语言唤醒文件

### 7、创建ai大模型key

### 8、把获取的key配置到启动文件中

### 9、启动程序
