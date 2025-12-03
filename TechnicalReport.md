# Hybrid Market Forecasting: Sentiment and Structure Analysis

## 1. Executive Summary

This project presents a framework for **Hybrid Market Forecasting** in Forex markets, designed to capture both technical price action and fundamental news drivers. We validate this approach using **Gold (XAU/USD)** as a primary case study. By integrating high-frequency price structure with GDELT news sentiment, we developed a hybrid trading strategy. Our results demonstrate that incorporating sentiment features significantly improves risk-adjusted returns compared to a structure-only approach, particularly during volatile market regimes.

## 2. Introduction

### 2.1 Problem Statement
Forex and commodity markets are influenced by a complex interplay of technical factors (price action, trends) and fundamental drivers (news, global events). Traditional models often focus exclusively on one domain, missing the holistic picture. This project aims to bridge this gap by creating a unified, hybrid model.

### 2.2 Hypothesis
We hypothesize that a machine learning model (XGBoost) can learn to leverage both **structural pivots** (Fibonacci/Impulse) and **sentiment decay signals** to predict short-term price direction more accurately than baseline strategies. While applicable to various currency pairs, we test this hypothesis on the "Sweet Spot" regime (2020-2023) of XAU/USD.

## 3. Methodology Overview

Our approach combines two distinct data streams into a unified predictive pipeline.

### 3.1 Data Sources
*   **Price Data**: 15-minute OHLCV data (Case Study: XAU/USD).
*   **Sentiment Data**: GDELT Project (Global Database of Events, Language, and Tone), aggregated to 15-minute intervals.

### 3.2 Feature Engineering Concept
Instead of relying on standard indicators, we engineer features that capture the *physics* of the market:

*   **Market Structure**: We use a deterministic rule set to identify "Impulses" and "Retracements" into Fibonacci zones. This allows us to define objective market pivots without look-ahead bias. *(See Section 4.2 for detailed detection logic)*.
*   **Sentiment Decay**: News doesn't impact the market instantly and vanish; it lingers. We model this using exponential decay functions (Fast and Slow) to create a "Sentiment Intensity" score. *(See Section 4.3 for mathematical formulation)*.

![Sentiment Feature Trends](images/sentiment_feature_trends.png)
*Figure 1: Trends in Sentiment Features over time.*

### 3.3 Model Architecture
We employ an **XGBoost Classifier** to predict the probability of an "Up" or "Down" move over an 8-hour horizon. The model is trained to recognize when sentiment confirms a structural setup. *(See Section 4.4 for model details)*.

## 4. Technical Implementation

### 4.1 Leak-Free Pipeline Design

All components are implemented under strict chronological constraints. Structure-based features (impulses, retracements, reversals, and confirmations) are computed using only information available up to the current bar. Label generation relies exclusively on future price movements and is fully isolated from feature computation. A chronological train–test split eliminates look-ahead bias throughout the pipeline.

### 4.2 Structure Identification

Market structure is identified without reliance on ZigZag, fractals, or any backward-looking pivots. Instead, a deterministic rule set captures impulses, retracements, and reversals.

**Impulse Detection**

An impulse leg is defined as a monotonic sequence of closing prices:
*   **Bullish impulse**: consecutively increasing closes
*   **Bearish impulse**: consecutively decreasing closes

An impulse is locked upon the identification of a local extremum.

**Retracement Validation**

After an impulse is locked, the algorithm continuously monitors for a retracement into the Fibonacci Golden Zone, defined as:

$$ GZ = [0.382, 0.618] \times |H - L| $$

where $H$ and $L$ denote the impulse high and low, respectively.

A retracement is structurally valid only when price enters this interval after the impulse has been confirmed.

**Reversal and Confirmation Logic**

A reversal requires:
1.  A valid Golden Zone retracement
2.  A structurally objective reversal candle (e.g., hammer, engulfing pattern, or a strong close above/below the midpoint)
3.  A three-bar confirmation sequence, in which three consecutive bars support the reversal direction without violating impulse extremes

Upon completion, the signal bar is labeled:
*   **+1** for bullish reversals
*   **–1** for bearish reversals

### 4.3 Sentiment Feature Engineering

Sentiment dynamics are incorporated using news-derived tone and volume.

**Intensity Transformation**

To stabilize noisy intraday sentiment, raw tone values are transformed into intensity:

$$ Intensity = Tone \times \log(Volume) $$

**Exponential Decay Filtering**

Two decay channels capture both immediate and persistent sentiment influence:
*   **Fast decay** ($\lambda = 0.50$) — models short-term market reaction
*   **Slow decay** ($\lambda = 0.05$) — captures longer-term narrative context

These channels serve as contextual modifiers for the structure-based signals.

### 4.4 Forecasting Models

The prediction target is binary: whether the close price increases or decreases over the subsequent 32 bars (~8 hours).

The following models are evaluated:
*   **Structure-Only Model**: deterministic rule-based system triggered exclusively by confirmed Golden Zone reversals
*   **Sentiment-Only Model**: XGBoost classifier trained solely on decay-filtered sentiment features
*   **Moving Average Baseline**: directional forecast based on SMA-50 vs. SMA-200
*   **Hybrid Model**: compact XGBoost classifier using engineered features, including impulse metrics, retracement depth, Fibonacci proximity, reversal-strength indicators, sentiment decay signals, and interaction terms

### 4.5 Training and Evaluation Protocol

All experiments adhere to a strict chronological split:
*   **Training**: 2020–2022
*   **Primary Test**: 2023
*   **Out-of-Sample Stress Test**: 2024

Performance is assessed using:
*   **Statistical metrics**: Accuracy and F1-Score
*   **Trading metrics**: Net Return and Win Rate

This dual-domain evaluation ensures both statistical validity and practical trading relevance.

## 5. Experiments & Analysis

### 5.1 Feature Importance
Our analysis reveals that both structural and sentiment features play a crucial role. The interaction between sentiment and key Fibonacci levels proved to be a strong predictor.

![XGBoost Feature Importance](images/xgboost_feature_importance.png)
*Figure 2: Feature Importance ranking by Weight.*

![Feature Importance Gain](images/feature_importance_gain.png)
*Figure 3: Feature Importance ranking by Gain.*

### 5.2 Strategy Performance

#### Structure-Only Strategy
The baseline strategy, relying solely on price structure, showed moderate performance but suffered from significant drawdowns during chop.

![Structure Only Strategy](images/structure_only_strategy_equity_curve.png)
*Figure 4: Equity Curve for the Structure-Only Strategy.*

#### Hybrid Strategy (Structure + Sentiment)
The hybrid strategy, which filters trades based on sentiment confirmation, demonstrated a smoother equity curve and higher total returns.

![Hybrid Strategy](images/hybrid_strategy_c_equity_curve.png)
*Figure 5: Equity Curve for the Hybrid Strategy (Structure + Sentiment).*

## 6. Stress Testing

We subjected the model to stress tests across different years to evaluate robustness.

### 2023 Stress Test (Out-of-Sample)
![2023 Stress Test](images/2023_stress_test_model_vs_market_regime.png)
*Figure 6: Model performance vs. Market Regime in 2023.*

### 2024 Stress Test (Future/Forward Test)
![2024 Stress Test](images/2024_stress_test_model_vs_market_regime.png)
*Figure 7: Model performance vs. Market Regime in 2024.*

## 7. Conclusion

The integration of GDELT sentiment data with technical market structure analysis provides a tangible edge in forecasting Forex assets like XAU/USD. The Hybrid Strategy successfully filters out low-probability trades, resulting in improved risk-adjusted returns. Future work could explore deep learning architectures (LSTMs) for sequence modeling and more granular sentiment analysis using LLMs.

---
*Generated for Final Project Submission*