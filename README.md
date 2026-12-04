# Bank Customer Churn Prediction

Bank mijozi bankni tark etadimi (`Exited = 1`) yoki yo'qmi (`Exited = 0`) — ehtimollikni bashorat qilish (binary classification). Mohirdev kursi sertifikati uchun Kaggle musobaqasi.

## Natijalar

**Baholash metrikasi:** ROC AUC (kattaroq yaxshiroq).

| Model | ROC AUC (5-fold CV) |
|---|---|
| Logistic Regression (baseline) | 0.8817 |
| LightGBM | 0.9335 |
| XGBoost | 0.9335 |
| CatBoost | 0.9336 |
| **Blend (LightGBM + XGBoost + CatBoost)** | **0.9340** |

**Kaggle natijasi:** Private Score **0.93829** (Kaggle'da ishga tushirilgan versiya).

## Ma'lumot

15 000 qatorli train va 10 000 qatorli test. Maqsad ustuni: `Exited`. Ketgan mijozlar ulushi ≈ 19.85% (nomutanosib), shuning uchun accuracy emas, ROC AUC ishlatilgan.

Ma'lumot fayllari musobaqa qoidalari tufayli repozitoriyga qo'shilmagan. Ularni Kaggle'dan yuklab olib `data/` papkasiga joylang (batafsil: `data/README.md`).

- Musobaqa: [Kaggle musobaqa linkini shu yerga qo'ying]
- Kaggle notebook: https://www.kaggle.com/code/sherzodovna12/bank-customer-churn-prediction

## Usul

1. EDA: yetishmayotgan qiymatlar yo'q; Geography, NumOfProducts, faollik va yosh bo'yicha churn farqlari.
2. Feature engineering: nisbiy ko'rsatkichlar (`BalanceSalary`, `AgeTenure`, ...), `ZeroBalance`, takrorlanish sonlari (`CustCount`, `SurnameCount`, `KeyCount`). Target ishlatilmaydi (leakage yo'q).
3. 5-fold Stratified CV, out-of-fold (OOF) prognozlar bo'yicha baholash.
4. Modellar: Logistic Regression (baseline), LightGBM, XGBoost, CatBoost.
5. Yakuniy prognoz: uchta boosting modelining o'rtachasi.

## Repozitoriy tuzilmasi

```
.
├── bank_churn_prediction.ipynb   # to'liq ish: EDA, feature engineering, modellar, submission
├── requirements.txt
├── submission.csv       # notebook yaratgan natija fayli
└── data/                # train.csv, test.csv, sample_submission.csv shu yerga qo'yiladi
```

## Ishga tushirish

**Variant 1 — Kaggle'da.** Notebook'ni Kaggle'ga import qiling, **Add Input** orqali musobaqani ulang va **Run All** bosing. Kod `/kaggle/input` ichidan fayllarni o'zi topadi.

**Variant 2 — o'z kompyuteringizda.**
```bash
git clone <repozitoriy-linki>
cd <repozitoriy-papkasi>
pip install -r requirements.txt
# train.csv, test.csv, sample_submission.csv ni data/ papkasiga joylang
jupyter notebook bank_churn_prediction.ipynb
```
Notebook `data/` papkasidagi fayllarni o'zi topadi, yo'lni qo'lda o'zgartirish shart emas.

## Muallif

[Ismingiz] · Kaggle: [kaggle-username] · GitHub: [github-username]

Kod AI yordamchi (Claude) ko'magida tayyorlangan. Muallif uni o'quv maqsadida o'rganmoqda va rivojlantirmoqda.
