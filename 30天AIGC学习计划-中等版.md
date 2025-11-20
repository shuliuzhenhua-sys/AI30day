# 30天AIGC学习计划 - 中等版 🚀

## 学习目标
通过30天的系统学习，掌握AI内容生成的核心工具和API使用，能够独立开发简单的AIGC应用，完成实用的项目。

**适合人群：**
- 有基础编程能力（Python基础）
- 想学习API调用和简单开发
- 每天有1-2小时学习时间
- 希望做出可用的项目，不只是体验工具

**前置要求：**
- 会基本的Python语法
- 会用命令行（可选，但推荐）
- 有GitHub账号（可选）

---

## 第一周：基础入门与API使用（Day 1-7）

### Day 1: AIGC基础与工具注册
**学习时间：1小时**

**学习内容：**
- AIGC的基本概念和应用
- 主流工具介绍和注册
- 了解API和SDK的区别

**实践任务：**
- [ ] 注册ChatGPT、Claude账号
- [ ] 注册图像生成工具（DALL-E或Midjourney）
- [ ] 阅读OpenAI API文档概览
- [ ] 整理工具对比表格

**学习资源：**
- OpenAI官方文档：https://platform.openai.com/docs
- Anthropic文档：https://docs.anthropic.com/

---

### Day 2: OpenAI API基础使用
**学习时间：1.5小时**

**学习内容：**
- API密钥获取和配置
- Python SDK安装和使用
- 基础文本生成API调用
- 参数理解（temperature, max_tokens等）

**实践任务：**
- [ ] 获取OpenAI API密钥
- [ ] 安装openai库：`pip install openai python-dotenv`
- [ ] 编写第一个API调用脚本
- [ ] 测试不同的参数效果

**代码示例：**
```python
import os
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

response = client.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=[
        {"role": "system", "content": "你是一位专业的写作助手"},
        {"role": "user", "content": "写一首关于春天的诗"}
    ],
    temperature=0.7,
    max_tokens=200
)

print(response.choices[0].message.content)
```

**实践项目：**
- 创建一个文本生成函数
- 实现简单的对话循环
- 保存对话历史到文件

---

### Day 3: Prompt工程实践
**学习时间：1.5小时**

**学习内容：**
- Prompt设计原则
- 角色设定和上下文管理
- Few-shot和Chain-of-Thought
- Prompt模板设计

**实践任务：**
- [ ] 设计5个不同场景的Prompt模板
- [ ] 实现一个Prompt管理类
- [ ] 对比不同Prompt策略的效果
- [ ] 创建Prompt库（JSON文件）

**代码实践：**
```python
class PromptManager:
    def __init__(self):
        self.templates = {
            "article": "你是一位专业作家。请写一篇关于{topic}的文章，字数约{words}字。",
            "translation": "你是一位翻译专家。请将以下{source_lang}翻译成{target_lang}：{text}",
            "summary": "请总结以下内容，控制在{length}字以内：{content}"
        }
    
    def get_prompt(self, template_name, **kwargs):
        return self.templates[template_name].format(**kwargs)
```

**实践项目：**
- 开发一个Prompt测试工具
- 批量测试不同Prompt效果
- 建立自己的Prompt库

---

### Day 4: 图像生成API使用
**学习时间：1.5小时**

**学习内容：**
- DALL-E API使用
- 图像生成参数理解
- 图像Prompt编写技巧
- 图像下载和保存

**实践任务：**
- [ ] 获取DALL-E API访问权限
- [ ] 编写图像生成脚本
- [ ] 实现批量图像生成
- [ ] 创建图像Prompt优化工具

**代码示例：**
```python
from openai import OpenAI
import requests
from io import BytesIO
from PIL import Image

client = OpenAI()

response = client.images.generate(
    model="dall-e-3",
    prompt="a beautiful sunset over mountains, realistic style, 4K quality",
    size="1024x1024",
    quality="standard",
    n=1,
)

image_url = response.data[0].url
# 下载并保存图片
img_data = requests.get(image_url).content
img = Image.open(BytesIO(img_data))
img.save("generated_image.png")
```

**实践项目：**
- 开发图像生成工具
- 实现图像风格转换（通过Prompt）
- 创建图像批量生成脚本

---

### Day 5: 流式输出与对话系统
**学习时间：1.5小时**

**学习内容：**
- 流式API使用
- 对话历史管理
- 上下文窗口理解
- 多轮对话实现

**实践任务：**
- [ ] 实现流式文本生成
- [ ] 开发简单的对话系统
- [ ] 实现对话历史保存和加载
- [ ] 添加对话上下文管理

**代码实践：**
```python
class ChatBot:
    def __init__(self):
        self.client = OpenAI()
        self.conversation_history = []
    
    def chat(self, user_input, stream=False):
        self.conversation_history.append({"role": "user", "content": user_input})
        
        response = self.client.chat.completions.create(
            model="gpt-3.5-turbo",
            messages=self.conversation_history,
            stream=stream
        )
        
        if stream:
            full_response = ""
            for chunk in response:
                if chunk.choices[0].delta.content:
                    content = chunk.choices[0].delta.content
                    print(content, end="", flush=True)
                    full_response += content
            print()
            return full_response
        else:
            assistant_message = response.choices[0].message.content
            self.conversation_history.append({
                "role": "assistant", 
                "content": assistant_message
            })
            return assistant_message
```

**实践项目：**
- 开发命令行聊天机器人
- 实现对话历史管理
- 添加流式输出显示

---

### Day 6: 音频生成API集成
**学习时间：1.5小时**

**学习内容：**
- TTS API使用（OpenAI TTS或ElevenLabs）
- 音频文件处理
- 批量语音生成
- 语音参数调优

**实践任务：**
- [ ] 注册ElevenLabs或使用OpenAI TTS
- [ ] 编写TTS脚本
- [ ] 实现文本批量转语音
- [ ] 添加语音风格选择

**代码示例：**
```python
from openai import OpenAI

client = OpenAI()

response = client.audio.speech.create(
    model="tts-1",
    voice="alloy",  # alloy, echo, fable, onyx, nova, shimmer
    input="你好，这是一段测试语音。"
)

response.stream_to_file("output.mp3")
```

**实践项目：**
- 开发文本转语音工具
- 实现批量处理
- 创建语音播报系统

---

### Day 7: 第一周项目 - 多功能AI助手
**学习时间：2小时**

**项目要求：**
开发一个命令行AI助手，包含以下功能：
- 文本生成（对话、写作、翻译）
- 图像生成
- 语音生成
- 对话历史管理
- 配置管理

**项目结构：**
```
ai_assistant/
├── main.py
├── config.py
├── text_generator.py
├── image_generator.py
├── audio_generator.py
├── chat_manager.py
└── requirements.txt
```

**完成标准：**
- [ ] 所有功能正常工作
- [ ] 代码结构清晰
- [ ] 有基本的错误处理
- [ ] 可以保存和加载配置

---

## 第二周：进阶功能与工具集成（Day 8-14）

### Day 8: 函数调用（Function Calling）
**学习时间：1.5小时**

**学习内容：**
- Function Calling概念
- 如何定义函数
- 函数调用流程
- 实际应用场景

**实践任务：**
- [ ] 学习Function Calling文档
- [ ] 实现一个天气查询函数
- [ ] 实现一个计算器函数
- [ ] 开发带函数调用的AI助手

**代码示例：**
```python
import json
from openai import OpenAI

client = OpenAI()

functions = [
    {
        "name": "get_weather",
        "description": "获取指定城市的天气",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {
                    "type": "string",
                    "description": "城市名称"
                }
            },
            "required": ["city"]
        }
    }
]

response = client.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=[{"role": "user", "content": "北京今天天气怎么样？"}],
    functions=functions
)

message = response.choices[0].message
if message.function_call:
    function_name = message.function_call.name
    arguments = json.loads(message.function_call.arguments)
    # 调用实际函数
    result = get_weather(arguments["city"])
```

**实践项目：**
- 开发支持函数调用的AI助手
- 集成多个实用函数（天气、计算、搜索等）

---

### Day 9: 批量处理与优化
**学习时间：1.5小时**

**学习内容：**
- 批量API调用
- 异步处理
- 错误处理和重试
- 成本控制

**实践任务：**
- [ ] 实现批量文本生成
- [ ] 使用异步提高效率
- [ ] 添加重试机制
- [ ] 实现成本统计

**代码实践：**
```python
import asyncio
from openai import AsyncOpenAI

client = AsyncOpenAI()

async def generate_text_async(prompt):
    response = await client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content

async def batch_generate(prompts):
    tasks = [generate_text_async(prompt) for prompt in prompts]
    results = await asyncio.gather(*tasks)
    return results

# 使用
prompts = ["写一首诗", "写一个故事", "写一篇文章"]
results = asyncio.run(batch_generate(prompts))
```

**实践项目：**
- 开发批量处理工具
- 实现异步处理
- 添加进度显示和错误处理

---

### Day 10: 内容后处理与优化
**学习时间：1.5小时**

**学习内容：**
- 文本后处理（格式化、润色）
- 图像后处理（调整、优化）
- 内容质量评估
- 自动化优化流程

**实践任务：**
- [ ] 实现文本格式化工具
- [ ] 实现图像后处理
- [ ] 开发内容质量评分
- [ ] 创建自动化优化流程

**代码实践：**
```python
def optimize_text(text, style="professional"):
    """使用AI优化文本"""
    client = OpenAI()
    response = client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[
            {"role": "system", "content": f"你是一位文本优化专家，擅长{style}风格的文本。"},
            {"role": "user", "content": f"请优化以下文本：\n{text}"}
        ]
    )
    return response.choices[0].message.content

def process_image(image_path):
    """图像后处理"""
    from PIL import Image, ImageEnhance
    
    img = Image.open(image_path)
    # 增强对比度
    enhancer = ImageEnhance.Contrast(img)
    img = enhancer.enhance(1.2)
    # 保存
    img.save(f"optimized_{image_path}")
```

**实践项目：**
- 开发内容优化工具
- 实现自动化处理流程

---

### Day 11: 多模态处理
**学习时间：1.5小时**

**学习内容：**
- GPT-4V图像理解
- 多模态Prompt设计
- 图像+文本生成
- 实际应用场景

**实践任务：**
- [ ] 使用GPT-4V分析图像
- [ ] 实现图像描述生成
- [ ] 开发图像问答系统
- [ ] 创建多模态内容生成工具

**代码示例：**
```python
import base64
from openai import OpenAI

def encode_image(image_path):
    with open(image_path, "rb") as image_file:
        return base64.b64encode(image_file.read()).decode('utf-8')

client = OpenAI()

base64_image = encode_image("image.png")

response = client.chat.completions.create(
    model="gpt-4-vision-preview",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "这张图片里有什么？详细描述一下。"},
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:image/png;base64,{base64_image}"
                    }
                }
            ]
        }
    ],
    max_tokens=300
)

print(response.choices[0].message.content)
```

**实践项目：**
- 开发图像分析工具
- 实现图像描述生成
- 创建多模态内容助手

---

### Day 12: 数据持久化与配置管理
**学习时间：1.5小时**

**学习内容：**
- 数据存储（JSON、SQLite）
- 配置管理
- 对话历史管理
- 用户偏好设置

**实践任务：**
- [ ] 实现SQLite数据库存储
- [ ] 开发配置管理系统
- [ ] 实现对话历史持久化
- [ ] 创建用户设置功能

**代码实践：**
```python
import sqlite3
import json
from datetime import datetime

class DatabaseManager:
    def __init__(self, db_path="ai_assistant.db"):
        self.conn = sqlite3.connect(db_path)
        self.init_db()
    
    def init_db(self):
        cursor = self.conn.cursor()
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS conversations (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                timestamp TEXT,
                user_message TEXT,
                assistant_message TEXT,
                model TEXT
            )
        """)
        self.conn.commit()
    
    def save_conversation(self, user_msg, assistant_msg, model):
        cursor = self.conn.cursor()
        cursor.execute("""
            INSERT INTO conversations (timestamp, user_message, assistant_message, model)
            VALUES (?, ?, ?, ?)
        """, (datetime.now().isoformat(), user_msg, assistant_msg, model))
        self.conn.commit()
    
    def get_conversation_history(self, limit=10):
        cursor = self.conn.cursor()
        cursor.execute("""
            SELECT * FROM conversations ORDER BY timestamp DESC LIMIT ?
        """, (limit,))
        return cursor.fetchall()
```

**实践项目：**
- 开发数据管理系统
- 实现配置持久化
- 创建历史记录查看功能

---

### Day 13: Web界面开发（Flask基础）
**学习时间：2小时**

**学习内容：**
- Flask基础
- 创建Web API
- 前端界面（简单HTML）
- 部署基础

**实践任务：**
- [ ] 安装Flask：`pip install flask`
- [ ] 创建简单的Web API
- [ ] 开发基础前端界面
- [ ] 实现文本生成Web应用

**代码示例：**
```python
from flask import Flask, request, jsonify, render_template
from openai import OpenAI

app = Flask(__name__)
client = OpenAI()

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/api/generate', methods=['POST'])
def generate():
    data = request.json
    prompt = data.get('prompt', '')
    
    response = client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
    
    return jsonify({
        'result': response.choices[0].message.content
    })

if __name__ == '__main__':
    app.run(debug=True)
```

**实践项目：**
- 开发简单的Web应用
- 实现文本生成界面
- 添加图像生成功能

---

### Day 14: 第二周项目 - Web版AI助手
**学习时间：2小时**

**项目要求：**
开发一个Web版本的AI助手，包含：
- 文本生成界面
- 图像生成界面
- 对话历史显示
- 配置管理界面

**完成标准：**
- [ ] Web界面可用
- [ ] 所有功能正常工作
- [ ] 有基本的错误提示
- [ ] 界面美观易用

---

## 第三周：高级功能与实战（Day 15-21）

### Day 15: LangChain基础
**学习时间：2小时**

**学习内容：**
- LangChain核心概念
- Chains和Agents
- 与OpenAI集成
- 实际应用

**实践任务：**
- [ ] 安装LangChain：`pip install langchain openai`
- [ ] 学习基础用法
- [ ] 实现简单的Chain
- [ ] 开发LangChain应用

**代码示例：**
```python
from langchain.llms import OpenAI
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate

llm = OpenAI(temperature=0.7)

prompt = PromptTemplate(
    input_variables=["topic"],
    template="写一篇关于{topic}的文章，500字左右。"
)

chain = LLMChain(llm=llm, prompt=prompt)
result = chain.run("人工智能")
print(result)
```

**实践项目：**
- 使用LangChain重构之前的应用
- 实现更复杂的Chain

---

### Day 16: 向量数据库与RAG基础
**学习时间：2小时**

**学习内容：**
- 向量数据库概念
- 文本嵌入（Embeddings）
- RAG基础实现
- 知识库构建

**实践任务：**
- [ ] 学习向量数据库基础
- [ ] 使用Chroma或FAISS
- [ ] 实现简单的RAG系统
- [ ] 构建知识问答应用

**代码示例：**
```python
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import Chroma
from langchain.text_splitter import CharacterTextSplitter
from langchain.document_loaders import TextLoader

# 加载文档
loader = TextLoader("knowledge.txt")
documents = loader.load()

# 分割文档
text_splitter = CharacterTextSplitter(chunk_size=1000, chunk_overlap=0)
texts = text_splitter.split_documents(documents)

# 创建向量数据库
embeddings = OpenAIEmbeddings()
vectorstore = Chroma.from_documents(texts, embeddings)

# 检索相关文档
query = "什么是人工智能？"
docs = vectorstore.similarity_search(query)

# 使用检索到的文档生成回答
```

**实践项目：**
- 开发简单的RAG系统
- 构建知识问答应用

---

### Day 17: 流式输出与实时交互
**学习时间：1.5小时**

**学习内容：**
- WebSocket基础
- 实时流式输出
- 前端实时显示
- 用户体验优化

**实践任务：**
- [ ] 实现WebSocket流式输出
- [ ] 开发实时对话界面
- [ ] 优化响应速度
- [ ] 添加加载状态

**代码实践：**
```python
from flask import Flask
from flask_socketio import SocketIO, emit
from openai import OpenAI

app = Flask(__name__)
socketio = SocketIO(app, cors_allowed_origins="*")
client = OpenAI()

@socketio.on('generate')
def handle_generate(data):
    prompt = data['prompt']
    
    stream = client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}],
        stream=True
    )
    
    for chunk in stream:
        if chunk.choices[0].delta.content:
            emit('chunk', {'content': chunk.choices[0].delta.content})
```

**实践项目：**
- 开发实时流式输出功能
- 优化用户体验

---

### Day 18: 错误处理与监控
**学习时间：1.5小时**

**学习内容：**
- 异常处理
- 重试机制
- 日志记录
- 错误监控

**实践任务：**
- [ ] 实现完善的错误处理
- [ ] 添加重试机制
- [ ] 实现日志系统
- [ ] 添加监控和告警

**代码实践：**
```python
import logging
import time
from functools import wraps
from openai import OpenAI, APIError, RateLimitError

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def retry_on_error(max_retries=3, delay=1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_retries):
                try:
                    return func(*args, **kwargs)
                except RateLimitError:
                    wait_time = delay * (2 ** attempt)
                    logger.warning(f"Rate limit hit, waiting {wait_time}s...")
                    time.sleep(wait_time)
                except APIError as e:
                    logger.error(f"API error: {e}")
                    if attempt == max_retries - 1:
                        raise
                    time.sleep(delay)
            return None
        return wrapper
    return decorator

@retry_on_error()
def generate_with_retry(prompt):
    client = OpenAI()
    response = client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content
```

**实践项目：**
- 完善错误处理系统
- 实现监控和日志

---

### Day 19: 成本优化
**学习时间：1.5小时**

**学习内容：**
- API成本分析
- 缓存策略
- 批量处理优化
- 成本控制

**实践任务：**
- [ ] 实现API调用统计
- [ ] 添加缓存机制
- [ ] 优化批量处理
- [ ] 实现成本预警

**代码实践：**
```python
from functools import lru_cache
import hashlib
import json

class CostTracker:
    def __init__(self):
        self.total_tokens = 0
        self.total_cost = 0.0
    
    def track_call(self, tokens, model="gpt-3.5-turbo"):
        # 根据模型计算成本（示例）
        cost_per_1k = {
            "gpt-3.5-turbo": 0.002,
            "gpt-4": 0.03
        }
        cost = (tokens / 1000) * cost_per_1k.get(model, 0.002)
        self.total_tokens += tokens
        self.total_cost += cost
        return cost

# 缓存机制
@lru_cache(maxsize=100)
def cached_generate(prompt_hash, prompt):
    client = OpenAI()
    response = client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content

def generate_with_cache(prompt):
    prompt_hash = hashlib.md5(prompt.encode()).hexdigest()
    return cached_generate(prompt_hash, prompt)
```

**实践项目：**
- 实现成本追踪系统
- 添加缓存优化

---

### Day 20: 第三方API集成
**学习时间：1.5小时**

**学习内容：**
- 其他AI服务API
- API统一封装
- 多模型切换
- 服务对比

**实践任务：**
- [ ] 集成Claude API
- [ ] 实现多模型支持
- [ ] 开发API统一接口
- [ ] 实现模型对比功能

**代码实践：**
```python
class MultiModelClient:
    def __init__(self):
        self.openai_client = OpenAI()
        # 可以添加其他客户端
    
    def generate(self, prompt, model="openai"):
        if model == "openai":
            response = self.openai_client.chat.completions.create(
                model="gpt-3.5-turbo",
                messages=[{"role": "user", "content": prompt}]
            )
            return response.choices[0].message.content
        # 可以添加其他模型
```

**实践项目：**
- 开发多模型支持系统
- 实现模型对比功能

---

### Day 21: 第三周项目 - 完整AI应用
**学习时间：2.5小时**

**项目要求：**
开发一个完整的AI应用，包含：
- Web界面
- 多种生成功能
- 对话历史管理
- 用户配置
- 错误处理
- 成本追踪

**完成标准：**
- [ ] 功能完整可用
- [ ] 代码结构清晰
- [ ] 有完善的错误处理
- [ ] 有基本的文档

---

## 第四周：项目优化与部署（Day 22-28）

### Day 22-23: 项目优化
**学习时间：每天1.5小时**

**任务清单：**
- [ ] 代码重构和优化
- [ ] 性能优化
- [ ] 用户体验改进
- [ ] 添加新功能

---

### Day 24-25: 测试与文档
**学习时间：每天1.5小时**

**任务清单：**
- [ ] 编写单元测试
- [ ] 编写使用文档
- [ ] 创建README
- [ ] 准备演示

---

### Day 26-27: 部署准备
**学习时间：每天1.5小时**

**任务清单：**
- [ ] 学习部署基础（可选）
- [ ] 准备部署配置
- [ ] 环境变量配置
- [ ] 部署测试

**部署选项：**
- **本地运行**：最简单
- **Vercel/Netlify**：前端部署
- **Railway/Render**：全栈部署
- **Docker**：容器化部署（可选）

---

### Day 28: 第四周总结
**学习时间：1小时**

**任务清单：**
- [ ] 项目最终检查
- [ ] 整理代码和文档
- [ ] 准备项目展示
- [ ] 总结学习成果

---

## 最后阶段：总结与提升（Day 29-30）

### Day 29: 技术总结
**学习时间：1小时**

**任务清单：**
- [ ] 回顾30天学习内容
- [ ] 整理技术栈
- [ ] 总结最佳实践
- [ ] 编写技术文档

---

### Day 30: 未来规划
**学习时间：1小时**

**任务清单：**
- [ ] 评估学习成果
- [ ] 确定深入方向
- [ ] 制定后续计划
- [ ] 准备作品集

---

## 学习资源

### 官方文档
- **OpenAI API**：https://platform.openai.com/docs
- **Anthropic Claude**：https://docs.anthropic.com/
- **LangChain**：https://python.langchain.com/
- **Flask**：https://flask.palletsprojects.com/

### 推荐教程
- **OpenAI Cookbook**：https://github.com/openai/openai-cookbook
- **LangChain教程**：https://python.langchain.com/docs/get_started
- **FastAPI教程**（可选）：https://fastapi.tiangolo.com/

### 社区资源
- **GitHub**：搜索AIGC相关项目
- **Stack Overflow**：技术问题
- **Reddit**：r/OpenAI, r/LangChain

---

## 学习建议

1. **每天1-2小时**，保持持续学习
2. **理论与实践结合**，每学一个概念就写代码
3. **保存所有代码**，建立代码库
4. **遇到问题先搜索**，再提问
5. **完成所有实践任务**，不要跳过
6. **定期回顾**，总结学习成果
7. **分享项目**，获得反馈

---

## 项目建议

### 初级项目
1. **命令行AI助手** - 文本生成、对话
2. **图像生成工具** - 批量生成、风格转换
3. **文本转语音工具** - TTS集成

### 中级项目
1. **Web版AI助手** - 完整Web应用
2. **内容创作平台** - 多模态内容生成
3. **智能问答系统** - RAG实现

### 高级项目
1. **AI内容管理系统** - 完整后端+前端
2. **多模型对比平台** - 集成多个AI服务
3. **自动化内容工作流** - 完整自动化系统

---

## 学习检查清单

### 第一周
- [ ] 掌握了OpenAI API基础使用
- [ ] 能够编写Prompt工程代码
- [ ] 完成了第一个项目

### 第二周
- [ ] 掌握了函数调用
- [ ] 能够开发Web应用
- [ ] 完成了Web版项目

### 第三周
- [ ] 学习了LangChain
- [ ] 实现了RAG系统
- [ ] 完成了完整应用

### 第四周
- [ ] 优化了项目
- [ ] 编写了文档
- [ ] 准备部署

---

## 常见问题

**Q: 需要多深的Python基础？**
A: 基础语法、函数、类、文件操作即可。不需要高级特性。

**Q: API费用怎么办？**
A: OpenAI有免费额度，合理使用足够学习。注意控制调用频率。

**Q: 不会Web开发怎么办？**
A: 可以只做命令行版本，或者学习Flask基础（很简单）。

**Q: 遇到错误怎么办？**
A: 先看错误信息，搜索解决方案，查看官方文档，最后提问。

**Q: 进度跟不上怎么办？**
A: 可以延长学习时间，或者跳过部分内容，重点完成项目。

---

**祝学习顺利！30天后，你将能够独立开发AIGC应用！** 🚀✨










