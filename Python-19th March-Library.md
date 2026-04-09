# Directory: `Python/19th March/Library`

## `knn.py`

### Source Code

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score, confusion_matrix

data = load_iris()
X = data.data
y = data.target

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42
)

model = KNeighborsClassifier(n_neighbors=3)
model.fit(X_train, y_train)

y_pred = model.predict(X_test)

correct = 0
wrong = 0

for i in range(len(y_pred)):
    if y_pred[i] == y_test[i]:
        correct += 1
    else:
        wrong += 1

print("\nCorrect Predictions:", correct)
print("Wrong Predictions:", wrong)

print("Accuracy:", round(accuracy_score(y_test, y_pred) * 100, 2), "%")
print("\nConfusion Matrix:\n", confusion_matrix(y_test, y_pred))
```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/19th March/Library/knn.py", line 1, in <module>
    from sklearn.datasets import load_iris
ModuleNotFoundError: No module named 'sklearn'

[Exit Code: 1]

```

## `linear_reg_2d.py`

### Source Code

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

x = np.array([1, 2, 3, 4, 5]).reshape(-1, 1)
y = np.array([2, 4, 5, 4, 5])

model = LinearRegression()
model.fit(x, y)

y_pred = model.predict(x)

print("Slope:", model.coef_[0])
print("Intercept:", model.intercept_)

plt.scatter(x, y)
plt.plot(x, y_pred)
plt.show()
```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/19th March/Library/linear_reg_2d.py", line 1, in <module>
    import numpy as np
ModuleNotFoundError: No module named 'numpy'

[Exit Code: 1]

```

## `neural.py`

### Source Code

```python
from sklearn.datasets import load_iris
from sklearn.neural_network import MLPClassifier
from sklearn.metrics import accuracy_score, confusion_matrix

iris = load_iris()
X = iris.data
Y = iris.target

model = MLPClassifier(
    hidden_layer_sizes=(13,),
    activation="relu",
    solver="adam",
    learning_rate_init=0.001,
    max_iter=1000
)

model.fit(X, Y)

y_pred = model.predict(X)

print("Accuracy:", round(accuracy_score(Y, y_pred) * 100, 2), "%")
```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/19th March/Library/neural.py", line 1, in <module>
    from sklearn.datasets import load_iris
ModuleNotFoundError: No module named 'sklearn'

[Exit Code: 1]

```

## `q14_lib.py`

### Source Code

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

data = np.loadtxt("Advertising.csv", delimiter=",", skiprows=1)

X = data[:, 1:4]
y = data[:, 4]

model = LinearRegression()
model.fit(X, y)
y_pred = model.predict(X)

plt.scatter(X[:, 0], y)
plt.plot(X[:, 0], y_pred)
plt.show()

print(model.coef_, model.intercept_)

```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/19th March/Library/q14_lib.py", line 1, in <module>
    import numpy as np
ModuleNotFoundError: No module named 'numpy'

[Exit Code: 1]

```

## `q15.py`

### Source Code

```python
from sklearn.tree import DecisionTreeClassifier, plot_tree
from sklearn.datasets import load_iris
import matplotlib.pyplot as plt

data = load_iris()
X, y = data.data, data.target

model = DecisionTreeClassifier(criterion="entropy")
model.fit(X, y)

print(model.predict(X[:5]))

plt.figure(figsize=(12, 8))
plot_tree(
    model,
    feature_names=data.feature_names,
    class_names=data.target_names,
    filled=True
)
plt.show()

```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/19th March/Library/q15.py", line 1, in <module>
    from sklearn.tree import DecisionTreeClassifier, plot_tree
ModuleNotFoundError: No module named 'sklearn'

[Exit Code: 1]

```

## `xor_classifier.py`

### Source Code

```python
from sklearn.neural_network import MLPClassifier
from sklearn.metrics import accuracy_score

X = [
    [0, 0],
    [0, 1],
    [1, 0],
    [1, 1],
]
Y = [0, 1, 1, 0]

model = MLPClassifier(
    hidden_layer_sizes=(4,),
    activation="tanh",
    solver="adam",
    max_iter=10000,
    random_state=42
)

model.fit(X, Y)

y_pred = model.predict(X)

print("Predictions:", y_pred)
print("Accuracy:", round(accuracy_score(Y, y_pred) * 100, 2), "%")

```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/19th March/Library/xor_classifier.py", line 1, in <module>
    from sklearn.neural_network import MLPClassifier
ModuleNotFoundError: No module named 'sklearn'

[Exit Code: 1]

```

