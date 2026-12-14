# 🐸 呱呱英语池塘 · Froggy English Pond

给幼儿园大班孩子（5-6 岁）做的英语启蒙网页小应用，单文件、无依赖、离线可玩。

## ✨ 内容

- **🔤 字母荷叶** — 26 个字母的发音、口诀与代表单词，配"帮呱呱捉虫子"游戏
- **🍎 单词池塘** — 6 本呱呱故事书，每个故事教 6 个单词：
  1. 《呱呱找朋友》· 动物（cat / dog / duck / bird / pig / rabbit）
  2. 《呱呱的野餐》· 食物（apple / banana / bread / milk / egg / fish）
  3. 《彩色的池塘》· 颜色（red / blue / green / yellow / orange / pink）
  4. 《呱呱数虫子》· 数字（one ~ six）
  5. 《呱呱的小身体》· 五官（eyes / ears / nose / mouth / hands / feet）
  6. 《呱呱的家》· 家人（mommy / daddy / grandma / grandpa / baby / family）

  每本故事的流程：**听故事（自动朗读+单词高亮）→ 🧩 连线题 → 单词复习（跟读识别）→ 听音选图游戏**
- 🚧 儿歌舞台、对话森林：规划中

## 🎮 设计原则

- 语音用浏览器自带 TTS（美式英语，0.82 倍速），所有图片点击都会发声
- 跟读识别宽松判定：读出声就算过，绝不惩罚孩子
- 星星奖励 + 进度自动保存（localStorage），关掉再开都在
- 大按钮、大字体，适合学龄前儿童点按

## 📖 使用

下载 [青蛙英语池塘.html](./青蛙英语池塘.html)，双击用 Edge / Chrome 打开即可：

- 朗读不需要联网
- 🎤 跟读识别需要联网（浏览器语音识别）；不支持的浏览器会自动隐藏该按钮

## 🛠 技术

纯原生 HTML + CSS + JavaScript 单文件（约 50KB），Web Speech API（speechSynthesis / SpeechRecognition）+ Web Audio 音效，无任何框架与外部依赖。
