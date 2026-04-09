# Directory: `Python/19th March/Scratch`

## `15b.py`

### Source Code

```python
def gini(data):
    total = len(data)
    count = {}
    for row in data:
        label = row[-1]
        count[label] = count.get(label,0) + 1

    g = 1
    for c in count.values():
        p = c/total
        g -= p*p
    return g

def gini_split(data, index):
    values = set([row[index] for row in data])
    weighted = 0

    for v in values:
        subset = [row for row in data if row[index] == v]
        weighted += (len(subset)/len(data)) * gini(subset)

    return weighted

print("Gini (Outlook):", gini_split(data, 0))
print("Gini (Temp):", gini_split(data, 1))
```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/19th March/Scratch/15b.py", line 24, in <module>
    print("Gini (Outlook):", gini_split(data, 0))
                                        ^^^^
NameError: name 'data' is not defined

[Exit Code: 1]

```

## `q14.py`

### Source Code

```python
import matplotlib.pyplot as plt

X = [1, 2, 3, 4, 5]
Y = [2, 4, 5, 4, 5]

n = len(X)

sum_x = sum(X)
sum_y = sum(Y)
sum_xy = sum([X[i]*Y[i] for i in range(n)])
sum_x2 = sum([x*x for x in X])

m = (n*sum_xy - sum_x*sum_y) / (n*sum_x2 - sum_x*sum_x)
c = (sum_y - m*sum_x) / n

Y_pred = [m*x + c for x in X]

plt.scatter(X, Y)
plt.plot(X, Y_pred)
plt.xlabel("X")
plt.ylabel("Y")
plt.title("Simple Linear Regression")
plt.show()

```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/19th March/Scratch/q14.py", line 1, in <module>
    import matplotlib.pyplot as plt
ModuleNotFoundError: No module named 'matplotlib'

[Exit Code: 1]

```

## `q14_multiple.py`

### Source Code

```python
X1 = [1,2,3,4,5]
X2 = [2,1,3,5,4]
Y  = [3,3,6,9,9]

n = len(X1)

sum_x1 = sum(X1)
sum_x2 = sum(X2)
sum_y  = sum(Y)

sum_x1x1 = sum([x*x for x in X1])
sum_x2x2 = sum([x*x for x in X2])
sum_x1x2 = sum([X1[i]*X2[i] for i in range(n)])

sum_x1y = sum([X1[i]*Y[i] for i in range(n)])
sum_x2y = sum([X2[i]*Y[i] for i in range(n)])

A = [
    [n, sum_x1, sum_x2],
    [sum_x1, sum_x1x1, sum_x1x2],
    [sum_x2, sum_x1x2, sum_x2x2]
]

B = [sum_y, sum_x1y, sum_x2y]

def solve(A, B):
    for i in range(3):
        pivot = A[i][i]
        for j in range(3):
            A[i][j] /= pivot
        B[i] /= pivot

        for k in range(3):
            if k != i:
                factor = A[k][i]
                for j in range(3):
                    A[k][j] -= factor * A[i][j]
                B[k] -= factor * B[i]
    return B

b0, b1, b2 = solve(A, B)

print("Intercept:", b0)
print("b1:", b1)
print("b2:", b2)
```

### Output

```text
Intercept: 0.0
b1: 1.0
b2: 1.0

[Exit Code: 0]

```

## `q15.py`

### Source Code

```python
import math

data = [
    ['Sunny','Hot','No'],
    ['Sunny','Hot','No'],
    ['Overcast','Hot','Yes'],
    ['Rain','Mild','Yes'],
    ['Rain','Cool','Yes']
]

def entropy(data):
    total = len(data)
    count = {}
    for row in data:
        label = row[-1]
        count[label] = count.get(label,0) + 1

    ent = 0
    for c in count.values():
        p = c/total
        ent -= p * math.log2(p)
    return ent

def split(data, index, value):
    return [row for row in data if row[index] == value]

def info_gain(data, index):
    total_entropy = entropy(data)
    values = set([row[index] for row in data])

    weighted = 0
    for v in values:
        subset = split(data, index, v)
        weighted += (len(subset)/len(data)) * entropy(subset)

    return total_entropy - weighted

print("Entropy:", entropy(data))
print("Gain (Outlook):", info_gain(data, 0))
print("Gain (Temp):", info_gain(data, 1))

```

### Output

```text
Entropy: 0.9709505944546686
Gain (Outlook): 0.9709505944546686
Gain (Temp): 0.4199730940219749

[Exit Code: 0]

```

## `q15b.py`

### Source Code

```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.datasets import load_iris

data = load_iris()
X, y = data.data, data.target

model = DecisionTreeClassifier(criterion="gini")
model.fit(X, y)

print(model.predict(X[:5]))
```

### Output

```text
Traceback (most recent call last):
  File "/home/runner/work/AI-Algorithms/AI-Algorithms/Python/19th March/Scratch/q15b.py", line 1, in <module>
    from sklearn.tree import DecisionTreeClassifier
ModuleNotFoundError: No module named 'sklearn'

[Exit Code: 1]

```

## `q16.py`

### Source Code

```python
import math

X = [1,2,3,4,5]
Y = [0,0,0,1,1]

w = 0
b = 0
lr = 0.1

def sigmoid(z):
    return 1/(1 + math.exp(-z))

for epoch in range(1000):
    dw = 0
    db = 0

    for i in range(len(X)):
        z = w*X[i] + b
        y_pred = sigmoid(z)

        dw += (y_pred - Y[i]) * X[i]
        db += (y_pred - Y[i])

    w -= lr * dw
    b -= lr * db

print("Weight:", w)
print("Bias:", b)

for x in X:
    print(sigmoid(w*x + b))

```

### Output

```text
Weight: 3.4168985402990253
Bias: -11.791581826467832
0.00023057972138613064
0.006979425712778802
0.17640648349605012
0.8671524232015034
0.9949980397180168

[Exit Code: 0]

```

## `q17.py`

### Source Code

```python
import math

data = [
    [5.1,3.5,1.4,0.2,'A'],
    [4.9,3.0,1.4,0.2,'A'],
    [6.2,3.4,5.4,2.3,'B'],
    [5.9,3.0,5.1,1.8,'B']
]

def distance(a, b):
    return math.sqrt(sum((a[i]-b[i])**2 for i in range(len(a))))

def knn(train, test, k):
    distances = []

    for row in train:
        d = distance(test, row[:-1])
        distances.append((d, row[-1]))

    distances.sort()

    neighbors = distances[:k]
    votes = {}

    for _, label in neighbors:
        votes[label] = votes.get(label,0) + 1

    return max(votes, key=votes.get)

test = [5.0,3.4,1.5,0.2]

prediction = knn(data, test, 3)
print("Prediction:", prediction)

```

### Output

```text
Prediction: A

[Exit Code: 0]

```

