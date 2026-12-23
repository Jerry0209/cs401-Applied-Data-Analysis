* anaemia: 贫血症
* diabetes: 糖尿病
* creatinine: 肌酐
* phosphkinase:
* platelets: 血小板
* serum: 血清


- Equations are specified using patsy formula syntax. Important operators are:
    1. `~` : Separates the left-hand side and right-hand side of a formula.
    2. `+` : Creates a union of terms that are included in the model.
    3. `:` : Interaction term.
    3. `*` : `a * b` is short-hand for `a + b + a:b`, and is useful for the common case of wanting to include all interactions between a set of variables.

    In a regression formula, `*` means:

> Include each variable’s individual effect and their interaction effect.

Thus,

```python
y ~ a * b
```

is shorthand for:

```python
y ~ a + b + a:b
```

Here:

- `a`: the effect of `a`
- `b`: the effect of `b`
- `a:b`: the interaction between `a` and `b`

An interaction means that **the effect of `a` may depend on the value of `b`**, and vice versa.

- Categorical variables C(a)
    - It can be binary variable 0 or 1



This formula specifies an ordinary least-squares regression:


> Model `time` using diabetes status and high-blood-pressure status as categorical predictors.

Mathematically, if both variables are binary (`0`/`1`), the model is approximately:

\[
\text{time}_i
= \beta_0
+ \beta_1\,I(\text{diabetes}_i=1)
+ \beta_2\,I(\text{high blood pressure}_i=1)
+ \varepsilon_i
\]

The terms mean:

- `time`: the outcome (dependent variable) being predicted.
- `~`: “is modeled as a function of.”
- `C(diabetes)`: treat `diabetes` as categorical, creating indicator/dummy variables.
- `C(high_blood_pressure)`: likewise, treat blood-pressure status as categorical.
- `+`: include both predictors as separate additive effects.
- An intercept is included automatically.

Assuming `0` is the reference category:

- \(\beta_0\): expected `time` for someone with neither diabetes nor high blood pressure.
- \(\beta_1\): average difference in `time` associated with diabetes, comparing people with the same blood-pressure status.
- \(\beta_2\): average difference in `time` associated with high blood pressure, comparing people with the same diabetes status.

For example:

| Diabetes | High BP | Predicted time |
|---:|---:|---|
| 0 | 0 | \(\beta_0\) |
| 1 | 0 | \(\beta_0+\beta_1\) |
| 0 | 1 | \(\beta_0+\beta_2\) |
| 1 | 1 | \(\beta_0+\beta_1+\beta_2\) |

There is **no interaction** in this formula. It assumes the diabetes effect is the same regardless of blood-pressure status. To allow their joint effect to differ, use:



print(df.loc[(df['diabetes'] == 0) & (df["high_blood_pressure"] == 0)]['time'].mean())

df.loc[condition]: select those rows
df.loc[condition]["time"]: select 'time column'
.mean(): calculate the mean





For example:

```python
time ~ C(diabetes) * C(high_blood_pressure)
```

expands to:

```python
time ~ (
    C(diabetes)
    + C(high_blood_pressure)
    + C(diabetes):C(high_blood_pressure)
)
```

For binary variables, the model is:

\[
time =
\beta_0
+ \beta_1 diabetes
+ \beta_2 highBP
+ \beta_3(diabetes \times highBP)
+ \varepsilon
\]

The predicted values are:

| Diabetes | High BP | Predicted `time` |
|---:|---:|---|
| 0 | 0 | \(\beta_0\) |
| 1 | 0 | \(\beta_0+\beta_1\) |
| 0 | 1 | \(\beta_0+\beta_2\) |
| 1 | 1 | \(\beta_0+\beta_1+\beta_2+\beta_3\) |

Here, \(\beta_3\) represents the additional effect of having **both conditions** beyond simply adding their separate effects.

For instance, suppose:

- diabetes alone decreases `time` by 5
- high blood pressure alone decreases `time` by 3
- having both decreases it by an additional 4

Then the combined difference is:

\[
-5 + (-3) + (-4) = -12
\]

Without the interaction (`a + b`), the model assumes that the effects are simply additive: \(-5-3=-8\). With `a * b`, the model can capture the extra combined effect.

Ordinary linear regression (最小二乘法) analytic solution
Logistic regression: 


Sure — here's a tiny worked example with toy numbers mimicking the notebook's structure:


coefficients    = [-1.16, 0.15, 0.42, -0.83]   # (first value is the Intercept, skipped via [1:])
variables       = ['Intercept', 'diabetes', 'high_bp', 'ejection_fraction']
standard_errors = [0.36, 0.30, 0.31, 0.18]
p_values        = [0.001, 0.61, 0.17, 0.00]

l1, l2, l3, l4 = zip(*sorted(zip(coefficients[1:], variables[1:], standard_errors[1:], p_values[1:])))
Step by step:

1. zip(coefficients[1:], variables[1:], standard_errors[1:], p_values[1:]) pairs up each predictor's values (intercept dropped):


[(0.15, 'diabetes', 0.30, 0.61),
 (0.42, 'high_bp', 0.31, 0.17),
 (-0.83, 'ejection_fraction', 0.18, 0.00)]
2. sorted(...) sorts these tuples by their first element (the coefficient):


[(-0.83, 'ejection_fraction', 0.18, 0.00),
 (0.15, 'diabetes', 0.30, 0.61),
 (0.42, 'high_bp', 0.31, 0.17)]
3. zip(*sorted_list) transposes rows into columns:


l1 = (-0.83, 0.15, 0.42)                                  # sorted coefficients
l2 = ('ejection_fraction', 'diabetes', 'high_bp')          # names, same new order
l3 = (0.18, 0.30, 0.31)                                    # standard errors, same order
l4 = (0.00, 0.61, 0.17)                                    # p-values, same order
So l2[i], l3[i], l4[i] still correctly correspond to l1[i] after sorting — nothing gets mismatched between a coefficient and its name/SE/p-value. That's exactly what the plot in the next cell needs: bars ordered by coefficient size, with correct labels and error bars attached.

2. sorted(...) sorts these tuples by their first element (the coefficient): I don't understand
When you call sorted() on a list of tuples, Python compares tuples lexicographically — like alphabetizing words: compare the first element of each tuple first; only if there's a tie does it look at the second element, and so on.

So for:


[(0.15, 'diabetes', 0.30, 0.61),
 (0.42, 'high_bp', 0.31, 0.17),
 (-0.83, 'ejection_fraction', 0.18, 0.00)]
sorted() looks at the first number in each tuple — 0.15, 0.42, -0.83 — and orders the tuples by that number, smallest to largest:


-0.83  <  0.15  <  0.42
So the whole tuples get reordered to match that ranking:


[(-0.83, 'ejection_fraction', 0.18, 0.00),   # smallest coefficient
 (0.15,  'diabetes',          0.30, 0.61),
 (0.42,  'high_bp',           0.31, 0.17)]   # largest coefficient
Each tuple moves as a whole unit — the name/SE/p-value stay glued to their coefficient, they just get carried along to wherever that tuple lands in the sort order. That's the key trick: because coefficient is the first element, sorting the tuples is equivalent to sorting by coefficient, and everything else just goes along for the ride.

Analogy: imagine sorting a list of (height, name) pairs like [(170, 'Bob'), (165, 'Ana')]. Sorting these tuples sorts people by height, and each name stays attached to its correct height — you'd never end up with Bob's name next to Ana's height.

log odds:


Logistic regression is used here because the outcome being predicted is:

```python
DEATH_EVENT
```

This is binary:

- `0`: the patient survived
- `1`: the patient died

Linear regression is designed for continuous outcomes such as height or time. If used for death, it could predict impossible values such as `-0.2` or `1.4`. Logistic regression instead produces probabilities between 0 and 1.

### From probability to log odds

Let \(p\) be the probability of death.

First, convert probability into **odds**:

\[
\text{odds}=\frac{p}{1-p}
\]

For example, if the probability of death is \(p=0.20\):

\[
\text{odds}=\frac{0.20}{0.80}=0.25
\]

This means the event is expected approximately once for every four non-events—odds of \(1:4\).

The **log odds**, also called the **logit**, is the natural logarithm of the odds:

\[
\text{log odds}
=
\log\left(\frac{p}{1-p}\right)
\]

For \(p=0.20\):

\[
\log(0.25)\approx-1.386
\]

Some useful reference values are:

| Probability \(p\) | Odds | Log odds |
|---:|---:|---:|
| 0.10 | 0.111 | −2.197 |
| 0.50 | 1 | 0 |
| 0.90 | 9 | 2.197 |

Therefore:

- Negative log odds mean \(p<0.5\).
- Zero log odds mean \(p=0.5\).
- Positive log odds mean \(p>0.5\).

### What logistic regression models

Logistic regression models the **log odds** as a linear combination of predictors:

\[
\log\left(\frac{p}{1-p}\right)
=
\beta_0+\beta_1x_1+\beta_2x_2+\cdots
\]

For example:

```python
DEATH_EVENT ~ serum_creatinine + age
```

means:

\[
\log\left(\frac{p(\text{death})}{1-p(\text{death})}\right)
=
\beta_0
+\beta_1(\text{serum creatinine})
+\beta_2(\text{age})
\]

The model then transforms the log odds back into a probability:

\[
p=\frac{1}{1+e^{-z}}
\]

where \(z=\beta_0+\beta_1x_1+\beta_2x_2\). This transformation guarantees that the predicted probability stays between 0 and 1.

### Interpreting coefficients

A logistic-regression coefficient represents a change in **log odds**, which is difficult to interpret directly. We normally exponentiate it:

\[
\text{odds ratio}=e^\beta
\]

For example, if a coefficient is \(0.66\):

\[
e^{0.66}\approx1.94
\]

A one-unit increase in that predictor multiplies the odds of death by approximately **1.94**, meaning the odds are about **94% higher**, while holding the other predictors constant.

Be careful: a 94% increase in **odds** is not necessarily a 94% increase in **probability**. The probability change depends on the initial probability.


The exercise asks you to fit the same predictors using two different outcome scales:

1. Predict `time` directly.
2. Predict `log(time)`.

This changes how the coefficients are interpreted.

### 1. Model without log transformation

```python
model_additive = smf.ols(
    formula=(
        "time ~ C(high_blood_pressure)"
        " + C(diabetes)"
        " + C(DEATH_EVENT)"
    ),
    data=df
).fit()

print(model_additive.summary())
```

Mathematically:

\[
time=\beta_0+\beta_1 highBP+\beta_2 diabetes+\beta_3 death+\varepsilon
\]

Here, the high-blood-pressure coefficient is an **additive effect measured in days**.

For example, suppose:

```text
C(high_blood_pressure)[T.1] = -25
```

Then patients with high blood pressure are predicted to have:

\[
25 \text{ fewer days}
\]

than patients without high blood pressure, holding diabetes and death status constant.

You can extract it with:

```python
bp_additive = model_additive.params[
    "C(high_blood_pressure)[T.1]"
]

print(bp_additive)
```

### 2. Model with log-transformed `time`

First create the new column:

```python
df["log_time"] = np.log(df["time"])
```

This requires all `time` values to be positive:

```python
(df["time"] <= 0).sum()
```

Then fit the model:

```python
model_multiplicative = smf.ols(
    formula=(
        "log_time ~ C(high_blood_pressure)"
        " + C(diabetes)"
        " + C(DEATH_EVENT)"
    ),
    data=df
).fit()

print(model_multiplicative.summary())
```

Mathematically:

\[
\log(time)
=
\gamma_0+\gamma_1 highBP+\gamma_2 diabetes+\gamma_3 death+\varepsilon
\]

After exponentiating both sides, this becomes approximately:

\[
time
=
e^{\gamma_0}
\times e^{\gamma_1 highBP}
\times e^{\gamma_2 diabetes}
\times e^{\gamma_3 death}
\times e^\varepsilon
\]

Therefore, the effects now multiply `time` instead of adding a fixed number of days.

### 3. Multiplicative effect

Extract and exponentiate the high-blood-pressure coefficient:

```python
bp_log_coefficient = model_multiplicative.params[
    "C(high_blood_pressure)[T.1]"
]

bp_multiplier = np.exp(bp_log_coefficient)

print(bp_log_coefficient)
print(bp_multiplier)
```

The interpretation depends on the value of `bp_multiplier`:

- `1.20`: expected time is multiplied by 1.20, meaning approximately **20% longer**.
- `0.80`: expected time is multiplied by 0.80, meaning approximately **20% shorter**.
- `1.00`: no difference.

The percentage effect is:

```python
percentage_effect = 100 * (bp_multiplier - 1)
print(percentage_effect)
```

For example, if the log-model coefficient is `-0.20`:

\[
e^{-0.20}\approx0.819
\]

Thus, patients with high blood pressure have approximately:

\[
(0.819-1)\times100\%=-18.1\%
\]

or **18.1% shorter time**, holding diabetes and death status constant.

So the central distinction is:

```text
Original model:  high blood pressure changes time by β days
Log-time model:  high blood pressure multiplies time by exp(γ)
```

The log model describes a proportional or percentage difference rather than a fixed difference in days.


Because `high_blood_pressure` is binary, “increase by one unit” specifically means changing from:

```text
high_blood_pressure = 0  →  high_blood_pressure = 1
```

That is, comparing a patient **without** high blood pressure to a patient **with** high blood pressure, while holding diabetes and death status constant.

If:

\[
e^{\beta_{\text{highBP}}}=1.20
\]

then:

\[
\text{predicted time with high BP}
=
1.20 \times
\text{predicted time without high BP}
\]

For example, if the predicted time without high blood pressure is 100 days:

\[
100 \times 1.20=120\text{ days}
\]

Therefore, the predicted time is **20% longer**:

\[
(1.20-1)\times100\%=20\%
\]

Similarly:

- Multiplier `1.50` means **50% longer**.
- Multiplier `0.80` means **20% shorter**.
- Multiplier `0.60` means **40% shorter**.
- Multiplier `1.00` means no difference.

So yes—but for this binary variable, it is clearer to say:

> Changing from no high blood pressure (`0`) to having high blood pressure (`1`) multiplies predicted time by 1.20, corresponding to a 20% increase.