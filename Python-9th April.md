# Directory: `Python/9th April`

## `bernoulli_classifier.py`

### Source Code

```python
import numpy as np
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, confusion_matrix
from sklearn.naive_bayes import BernoulliNB

iris = load_iris()
X = iris.data
Y = iris.target

X_binary = (X > X.mean(axis=0)).astype(int)

X_train, X_test, Y_train, Y_test = train_test_split(
    X_binary, Y, test_size=0.2, random_state=42
)

model = BernoulliNB()
model.fit(X_train, Y_train)

y_pred = model.predict(X_test)

print("BernoulliNB Accuracy:", round(accuracy_score(Y_test, y_pred) * 100, 2), "%")
print("\nConfusion Matrix:\n", confusion_matrix(Y_test, y_pred))

```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/9th April/bernoulli_classifier.py", line 1, in <module>
    import numpy as np
ModuleNotFoundError: No module named 'numpy'

[Exit Code: 1]

```

## `gaussian.py`

### Source Code

```python
import numpy as np
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, confusion_matrix
from sklearn.naive_bayes import BernoulliNB, GaussianNB, MultinomialNB

iris = load_iris()
X = iris.data
Y = iris.target

X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.2, random_state=42)

model = GaussianNB()
model.fit(X_train, Y_train)

y_pred = model.predict(X_test)

print("Accuracy:", round(accuracy_score(Y_test, y_pred) * 100, 2), "%")
print("\nConfusion Matrix:\n", confusion_matrix(Y_test, y_pred))
```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/9th April/gaussian.py", line 1, in <module>
    import numpy as np
ModuleNotFoundError: No module named 'numpy'

[Exit Code: 1]

```

## `multinomial_classifier.py`

### Source Code

```python
import numpy as np
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, confusion_matrix
from sklearn.naive_bayes import MultinomialNB
from sklearn.preprocessing import MinMaxScaler

iris = load_iris()
X = iris.data
Y = iris.target

scaler = MinMaxScaler()
X_scaled = scaler.fit_transform(X)
X_counts = (X_scaled * 10).astype(int)

X_train, X_test, Y_train, Y_test = train_test_split(
    X_counts, Y, test_size=0.2, random_state=42
)

model = MultinomialNB()
model.fit(X_train, Y_train)

y_pred = model.predict(X_test)

print("MultinomialNB Accuracy:", round(accuracy_score(Y_test, y_pred) * 100, 2), "%")
print("\nConfusion Matrix:\n", confusion_matrix(Y_test, y_pred))

```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/9th April/multinomial_classifier.py", line 1, in <module>
    import numpy as np
ModuleNotFoundError: No module named 'numpy'

[Exit Code: 1]

```

