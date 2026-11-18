# Torch
## Randint
```python
randint = torch.randint(0, 10, (3, 4))
print(randint)
randint = torch.randint(-100, 100, (6,))
print(randint)
```

```output
tensor([[0, 8, 9, 4], [9, 3, 7, 0], [1, 1, 6, 4]]) tensor([-90, -75, 14, 21, -48, -57])
```

## Tensor
```python
tensor = torch.tensor([[0.1,1.2], [2.2, 3.1], [4.9, 5.2]])
```

```python
zeroes = torch.zeros(2, 3)
```

```python
ones = torch.ones(3,4)
```

```python
input = torch.empty(2,3)
# Has garbage values 
```

```python
arange = torch.arange(10)
```

```python
linspace = torch.linspace(0, 10, steps=5)
```

```python
logspace = torch.logspace(0, 1, steps=5)
print(logspace)
# 10^0, 10^0.25, 10^0.5, 10^0.75, 10^1

# import matplotlib.pyplot as plt
# we'll plot the points
# plt.plot(logspace.numpy())
# plt.show()
```

```python
eye = torch.eye(3)
# Diagonal matrix
```

```python
a = torch.ones(2,3)
emptyLike = torch.empty_like(a) # Creates a tensor of the same shape as 'a' but with uninitialized values
print(emptyLike)
```

## More Torch Functions Used Regularly

```python
probabilities = torch.tensor([0.1, 0.9])
samples = torch.multinomial(probabilities, num_samples=10, replacement=True)
print(samples) # tensor([1, 1, 0, 1, 1, 1, 1, 1, 1, 1])
```

```python
tensor = torch.tensor([1,2,3,4])
out = torch.cat((tensor, torch.tensor([5])), dim=0)
print(out) # tensor([1, 2, 3, 4, 5])
```

```python
out = torch.tril(torch.ones(5,5))
# Triangle Lower: Lower Triangle Matrix
# Makes the upper triangle (other than the diagonal) zero
print(out)
```

```python
out = torch.triu(torch.ones(5,5))
print(out)
```

```python
out = torch.zeros(5,5).masked_fill(
  torch.tril(torch.ones(5,5)) == 0,float('-inf')
)
# All the spots that are not false (not zero) become
# value (ie. -inf)
print(out)
print(torch.exp(out))
```

```python
input = torch.zeros(2,3,4)
out = input.transpose(0,2) # Swap 0, with 2
print(out.shape)
```

```python
tensor1 = torch.tensor([1,2,3])
tensor2 = torch.tensor([4,5,6])
tensor3 = torch.tensor([7,8,9])

stacked = torch.stack([tensor1, tensor2, tensor3])
print(stacked)
```

## Torch.nn

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
```

### Linear

```python
sample = torch.tensor([10.,10.,10.])
linear = nn.Linear(3,3,bias=False)
# y = xW^T + b
# Sample has 3 features, and the linear layer has 3 output features
# so the weight matrix W will be of shape (3, 3).
# Since bias is set to False, there will be no bias term added to
# the output. The output of the linear layer will be computed as
# the dot product of the input sample and the weight matrix W.

# The values are initialized randomly from a uniform 
# distribution by default. The output will be a tensor of
# shape (3,) representing the transformed features after
# applying the linear transformation.
# U(-sqrt(k), sqrt(k)) where k = 1 / in_features = 1/3
print(linear.weight)
print(linear(sample))
```

```output
Parameter containing:
tensor([[-0.1923,  0.0323,  0.1064],
        [-0.3797, -0.3063,  0.1508],
        [ 0.1606,  0.5376,  0.0955]], requires_grad=True)
tensor([-0.5358, -5.3517,  7.9371], grad_fn=<SqueezeBackward4>)
```

### Softmax

```python
tensor1 = torch.tensor([1.0, 2.0, 3.0])
softmax = F.softmax(tensor1, dim=0)
print(softmax)

# Softmax(z) = exp(z) / sum(exp(z))
# It converts the input tensor into a probab distribution over
# the classes. The output values will be in the range (0, 1) and
# will sum to 1. The softmax function is often used in the final
# layer of a neural network for multi-class classification problems.
```

### Embedding

```python
vocabularySize = 1000
embeddingDim = 100
embedding = nn.Embedding(vocabularySize, embeddingDim)

inputIndices = torch.LongTensor([1, 5, 3, 2])
embeddedOutput = embedding(inputIndices)
print(embeddedOutput.shape)
print(embeddedOutput)
```

This is entirely random right now btw

## Dot Products & Matrix Multiplication

> [!info] Btw, in pytorch we use @ for matrix multiplication

> [!info] A quick reminder about n x m in matrices.
> n = number of rows, and m = number of columns

> [!info] Matrix Multiplication (Cross Product)
> We just do Output(i,j) = $\Sigma$ RowOf1(i) $\times$ ColumnOf2(j) 

```python
a = torch.tensor([[1,2], [3,4], [5,6]]) # 3x2 tensor
b = torch.tensor([[1,2,3], [4,5,6]]) # 2x3 tensor
result = torch.matmul(a, b) # 3x3 tensor
print(result)
result = torch.mm(a, b) # 3x3 tensor
print(result)
result = a @ b # 3x3 tensor
print(result)

# Matmul and @ are the same
# mm is only for 2D tensors / matrices
```

```python
int_64 = torch.randint(1, (3,2))
# int_64 = torch.randint(1000, (3,2))
float_32 = torch.rand((3, 2))
# float_32 *= 1000
print(int_64.dtype, float_32.dtype)
# result = int_64 @ float_32 # Error because diff dimensions
# result = int_64 @ float_32.T # Error because diff data types
result = int_64.float() @ float_32.T # Works because we typecast it
print(result)
```

# Making Our LLM

```python
import torch
print(torch.__version__)
print(torch.cuda.is_available())

blockSize = 8
batchSize = 4
```

```python
with open("wizardofoz.txt", 'r', encoding='utf-8') as f:
  text = f.read()

chars = sorted(set(text))
print(chars)
print(len(chars))
```

```python
string_to_int = { ch: i for i, ch in enumerate(chars) }
int_to_string = { i: ch for i, ch in enumerate(chars) }
encode = lambda s: [string_to_int[c] for c in s]
decode = lambda l: ''.join([int_to_string[i] for i in l])

# print(decode(encode("hello")))
# encoded_hello = torch.tensor(encode("hello"), dtype=torch.long)
# decoded_hello = decode(encoded_hello.tolist())
# print(encoded_hello)
# print(decoded_hello)
data = torch.tensor(encode(text), dtype=torch.long)
print(data[:100])
```

```python
n = int(0.8*len(data))
trainData = data[:n]
testData = data[n:]

def getBatch(split):
  data = trainData if split == 'train' else testData
  ix = torch.randint(len(data) - blockSize, (batchSize,))
  # ix is a 1d tensor of random integers between 0 and len(data) - blockSize - 1
  # these ints are the starting indices of the sequences that we'll select
  print(ix)
  x = torch.stack([data[i:i+blockSize] for i in ix])
  # x is a 2d tensor of shape (batchSize, blockSize): has the inputs
  y = torch.stack([data[i+1:i+blockSize+1] for i in ix])
  # y is a 2d tensor of shape (batchSize, blockSize): has the outputs/targets (next char)
  return x, y

x, y = getBatch('train')
print('inputs:', x.shape)
print(x)
print('targets:', y.shape)
print(y)
```

> [!info] Block Size
So, what it means is that we are going to look at the previous 5 characters to predict the next character.
X is the input and Y is the target. So, we are going to look at the previous 5 characters to predict the next character.
In the code below, we've defined a block size of 5, and we are going to look at the first 5 characters of the training data as input and the next character as the target. We will then loop through the block size and print out the input and target for each step.
Here, we aren't really predicting anything yet, we are just looking at the data and understanding how it is structured. We will be using this structure to train our model later on.

# Optimizers

We're using AdamW here

```python
class BigramLanguageModel(nn.Module): # nn.Module provides learnable parameters, .to(), .parameters() etc
  def __init__(self, vocabSize):
    super().__init__() # boot up the parent nn.Module machinery so PyTorch can track what's inside
    self.tokenEmbeddingTable = nn.Embedding(vocabSize, vocabSize)  
    # THE WHOLE MODEL: a vocabSize×vocabSize table; row i = scores for "what comes after char i"

  def forward(self, index, targets) -> torch.Tensor: 
  # index: (B,T) char ids; targets: (B,T) correct next chars (None when generating)
    logits = self.tokenEmbeddingTable(index)         
    # look up the row for every position: (B,T) → (B,T,C) — a score for every possible next char
    if targets is None:                              # no targets = we're generating, not training
      loss = None                                    # ...so there's nothing to score
    else:                                            # training: we know the right answers
      B, T, C = logits.shape                         # unpack: batch size, sequence length, vocab size
      logits = logits.view(B*T, C)                   # flatten the B×T grid into B*T rows: each row = one "which char comes next?" quiz
      targets = targets.view(B*T)                    # flatten the answers to match, one correct char id per quiz
      loss = F.cross_entropy(logits, targets)        # softmax each row → take the probability it gave the correct char → -log → average over all quizzes = ONE number, lower is better
    return logits, loss                              # predictions + how wrong they were

  def generate(self, index, maxNewTokens):           # index: starting seed (B,T); grow it by maxNewTokens characters
    for _ in range(maxNewTokens):                    # loop: predict one char → append it → repeat
      logits, loss = self.forward(index, targets=None)  # score every position, though we only need the last (loss is None, ignored)
      logits = logits[:, -1, :]                      # keep only the LAST time step's scores: (B,T,C) → (B,C) = "what follows the last char?"
      probs = F.softmax(logits, dim=-1)              # scores → probabilities (positive, each row sums to 1)
      index_next = torch.multinomial(probs, num_samples=1)  # roll a weighted die once per sequence → one sampled char id, (B,1)
      index = torch.cat((index, index_next), dim=1)  # glue the new char onto the end: T grows by 1
    return index                                     # seed + all generated ids; decode() it to read the story

model = BigramLanguageModel(vocabSize=len(chars))    # build it — the table starts as random numbers
m = model.to(device)                                 # copy the table onto GPU ('cuda') if available, else CPU

optimizer = torch.optim.AdamW(m.parameters(), lr=learningRate)  # the "updater": holds every learnable number, knows how to nudge them downhill; lr = nudge size
scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=maxIters, eta_min=learningRate * 0.05)  # shrink the lr along a cosine curve from lr down to 5% of it across maxIters steps

losses = []                                          # will hold average loss per 100 iterations (for the plot)
curr = 0                                             # running sum of the last 100 batch losses
for iter in range(1, maxIters+1):                    # one iteration = one study session
    xb, yb = getBatch('train')                       # 4 random 8-char chunks (xb) + their correct next chars (yb), both (4,8)
    logits, loss = model.forward(xb, yb)             # predict + measure wrongness: 4×8 = 32 quiz questions, one average loss
    optimizer.zero_grad(set_to_none=True)            # wipe last iteration's gradients — PyTorch ACCUMULATES them by default
    loss.backward()                                  # backprop: for every number in the table, which direction reduces the loss?
    optimizer.step()                                 # nudge every number a tiny step in that direction
    scheduler.step()                                 # shrink the learning rate a little for next time
    curr += loss.item()                              # add this batch's loss (as a plain float) to the running sum
    if iter % 100 == 0:                              # every 100 iterations...
        losses.append(curr/100)                      # ...record the average (single batches are noisy, averaging smooths the curve)...
        curr = 0                                     # ...and reset the accumulator
xAxis = [i * 100 for i in range(len(losses))]        # iteration numbers for the x-axis — note: computed but never used, plt.plot(losses) uses 0,1,2...
plt.plot(losses)                                     # draw the curve: should start near ln(vocabSize) (pure guessing) and fall
plt.xlabel('Iteration')                              # x-axis label
plt.ylabel('Loss')                                   # y-axis label
plt.title('Training Loss')                           # chart title
plt.show()                                           # render it
print(loss.item())                                   # final SINGLE batch's loss (losses[-1] would give you the smoother averaged number)

```

```python
optimizer = torch.optim.AdamW(m.parameters(), lr=learningRate)

scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(
    optimizer, T_max=maxIters, eta_min=learningRate * 0.05
)

losses = []

curr = 0
for iter in range(1, maxIters+1):
    xb, yb = getBatch('train')
    logits, loss = model.forward(xb, yb)

    optimizer.zero_grad(set_to_none=True)
    loss.backward()
    optimizer.step()
    scheduler.step()

    curr += loss.item()
    if iter % 100 == 0:
        losses.append(curr/100)
        curr = 0
        # print(f"Iteration {iter}: loss = {loss.item()}")

xAxis = [i * 100 for i in range(len(losses))]
plt.plot(losses)
plt.xlabel('Iteration')
plt.ylabel('Loss')
plt.title('Training Loss')
plt.show()

print(loss.item())
```

```python
context = torch.zeros((1, 1), dtype=torch.long, device=device)
generatedChars = decode(m.generate(context, maxNewTokens=500)[0].tolist())
print(generatedChars)
```

```text
“for tedevedin
Hesh honeo

“Ye, mee wey hithen be tcr he inkinorm ofod bowomend gang fllowarke comoroo brisharere
Semif intoullend wisa tyis salf uea foounto m Grer whedino if Dout and nllo
“arnk-s,”
hathe tons s m.

lit therth f f frexitingled deepy.
hetom Scangearntlithe t. on brothare bu to ond Whamy.’serond whof aserld. and d quply he teinlloby.
laloo Lithean gedmear pun la crero Witr we fapofow, fo troung,”
“a kisheirnd o iver ffof cos,” ansod we m Ond Sckn the teangy t ind
wad t t sand. f 
```


---

# Sources

[`Building A Large Language Model ~ Free Code Camp`](https://www.youtube.com/watch?v=UU1WVnMk4E8&t=4s)
