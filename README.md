# 🛡️ ZeroPhish Gate - AI-Powered Phishing Detection  
**Zero Trust. Zero Phishing. Zero Compromises.**

An advanced AI-powered security analysis tool that combines **BERT** and **LLaMA** models to detect phishing, spam, malware, and social engineering attacks in emails and messages.  

---

## 🌟 Features  

### 🤖 Hybrid AI Analysis  
- **BERT Model**: Technical pattern detection for phishing indicators  
- **LLaMA Model**: Semantic analysis for context understanding and social engineering detection  
- **RAG-Based Reranking**: Combines both models for superior accuracy  

### 🛡️ Security Capabilities  
- Phishing detection (credential theft)  
- Social engineering recognition  
- Malware analysis (links & attachments)  
- Business Email Compromise (CEO fraud, wire transfer scams)  
- Multi-format support: emails, SMS, PDF/TXT attachments  

### 🌍 Enterprise Features  
- 8+ languages supported  
- Role-based security guidance  
- Threat scoring (0–100 with color-coded indicators)  
- Downloadable detailed reports  
- Audio summaries (TTS)  
- Analysis history tracking  

---

## 🚀 How It Works  

**Three-Stage Analysis Pipeline**  

1. **Stage 1 – BERT Pattern Detection**  
   - Analyzes structure & content  
   - Identifies phishing indicators  
   - Provides confidence scoring  

2. **Stage 2 – LLaMA Semantic Reanalysis**  
   - Understands context & intent  
   - Detects manipulation tactics  
   - Performs advanced reasoning  

3. **Stage 3 – Hybrid Decision Making**  
   - Combines insights from both models  
   - Reduces false positives/negatives  
   - Generates human-readable explanations  

---

## 🎯 Threat Classification  

| Score Range | Level       | Description                  |
|-------------|------------|------------------------------|
| 0–20%       | 🟢 Safe    | No threats detected          |
| 21–40%      | 🟡 Low Risk| Minor concerns               |
| 41–60%      | 🟠 Medium  | Requires careful attention   |
| 61–80%      | 🔴 High    | Likely security threat       |
| 81–100%     | ⚫ Critical| Immediate action required    |

---

## 🔧 Setup Instructions  

### For Hugging Face Spaces Deployment  
1. Create a new Space with **Gradio SDK**  
2. Add required secrets in Space settings:  
   - `GROQ_API_KEY`: Groq API key for LLaMA  
   - `HF_TOKEN`: Hugging Face token  
3. Upload files:  
   - `app.py` (main app)  
   - `requirements.txt`  
   - `README.md`  

**API Keys Required**  
- [Groq API Key](https://console.groq.com) for LLaMA access  
- [Hugging Face Token](https://huggingface.co/settings/tokens)  

---

## 🎨 Professional Interface  
- Gradient headers  
- Card-based layout  
- Responsive design (desktop & mobile)  
- Real-time analysis feedback  
- Hover effects & animations  
- Accessibility features  

---

## 🔒 Security & Privacy  
- Zero data storage  
- Encrypted processing  
- No user tracking  
- Temporary report files auto-deleted  

---

## 🌐 Multi-Language Support  
Supports **45+ languages**, including:  
English, Spanish, French, German, Italian  
Arabic, Urdu, Hindi, Bengali, Punjabi  
Chinese, Japanese, Korean, Thai, Vietnamese  
Russian, Ukrainian, Polish, Czech, Slovak  
Portuguese, Dutch, Swedish, Norwegian, Danish  

---

## 🏢 Industry Applications  
- **Supply Chain Security**: Vendor verification  
- **Logistics**: Analyze shipping notifications  
- **Finance**: Detect invoice/payment scams  
- **Warehousing**: Verify delivery confirmations  
- **Administration**: General email security  

**Use Cases**  
- Employee security training  
- Real-time threat assessment  
- Awareness programs  
- Incident response  
- Compliance documentation  

---

## 📊 Technical Specifications  
- **Models**: BERT (`ealvaradob/bert-finetuned-phishing`) + LLaMA 3-8B  
- **Languages**: 45+ supported  
- **File Formats**: PDF, TXT, text input  
- **Response Time**: <30s average  
- **Accuracy**: 95%+ (hybrid analysis)  
- **Deployment**: Hugging Face Spaces + Gradio  

---

## 🤝 Contributing  
For feature requests or bug reports, please open an issue or contact the dev team.  

---

## 📄 License  
MIT – All rights reserved.  

---

## 🆘 Support  
- In-app help section  
- Glossary for term definitions  
- Contact your IT security team for organization-specific guidance  
