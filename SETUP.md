# Sadik Trader - সেট���প গাইড

## ইনস্টলেশন

### ১. Python ইনস্টল করুন
Python 3.8+ ইনস্টল করুন: https://www.python.org/

### ২. Repository ক্লোন করুন
```bash
git clone https://github.com/bdtoptrader295-dot/sadiktrader.git
cd sadiktrader
```

### ৩. ডিপেন্ডেন্সি ইনস্টল করুন
```bash
pip install -r requirements.txt
```

## কনফিগারেশন

### ১. Binance API কী পান

1. Binance এ যান: https://www.binance.com
2. অ্যাকাউন্ট → API Management
3. নতুন API কী তৈরি করুন
4. API কী এবং সিক্রেট কপি করুন

### ২. .env ফাইল তৈরি করুন

```bash
cp .env.example .env
```

`.env` ফাইলে আপনার API কী যোগ করুন:

```
BINANCE_API_KEY=your_api_key_here
BINANCE_SECRET_KEY=your_secret_key_here
```

### ৩. কনফিগারেশন কাস্টমাইজ করুন

`config.py` এ সম্পাদনা করুন:

```python
# ট্রেড করার পরিমাণ
TRADE_AMOUNT = 100  # USDT

# রিস্ক ম্যানেজমেন্ট
STOP_LOSS_PERCENT = 2      # 2%
TAKE_PROFIT_PERCENT = 5    # 5%

# AI থ্রেশহোল্ড
AI_CONFIDENCE_THRESHOLD = 0.65  # 65%
```

## চালানো

### সাধারণ মোড
```bash
python main.py
```

### ড্যাশবোর্ড মোড
```bash
python main.py dashboard
```

ড্যাশবোর্ড অ্যাক্সেস করুন: http://localhost:5000

## API এন্ডপয়েন্ট

- `GET /api/status` - ট্রেডিং স্ট্যাটাস
- `GET /api/trades` - ট্রেড হিস্ট্রি
- `GET /api/analyze/<pair>` - পেয়ার অ্যানালাইসিস

## লগ ফাইল

লগ ফাইল এখানে থাকে: `trading.log`

## নিরাপত্তা সতর্কতা

⚠️ **গুরুত্বপূর্ণ:**
- API কী কখনো শেয়ার করবেন না
- `.env` ফাইল গিটে কমিট করবেন না
- ছোট পরিমাণ দিয়ে শুরু করুন
- সবসময় রিস্ক ম্যানেজমেন্ট ব্যবহার করুন

## সমস্যা সমাধান

**কমিউনিকেশন এরর:**
- Binance সার্ভার স্ট্যাটাস চেক করুন
- ইন্টারনেট সংযোগ যাচাই করুন

**API এরর:**
- API কী এবং সিক্রেট সঠিক কিনা চেক করুন
- API পারমিশন সেটিংস যাচাই করুন

## সাপোর্ট

সমস্যা হলে GitHub Issues এ রিপোর্ট করুন।

---

Happy Trading! 🚀
