## Huffman Coding

## Aim

To implement Huffman coding to compress the data using Python programming.

## Software Used

1. Anaconda – Python 3.7
2. Jupyter Notebook / VS Code
3. Python
4. NumPy

## Algorithm

**Step 1:**
Get the input string from the user or initialize a sample string.

**Step 2:**
Calculate the frequency of occurrence of each character in the input string.

**Step 3:**
Create tree nodes for each character along with its corresponding frequency.

**Step 4:**
Sort the nodes based on their frequency and combine the two nodes having the smallest frequencies to construct the Huffman tree. Repeat this process until a single tree is formed.

**Step 5:**
Generate Huffman codes by assigning 0 to the left branch and 1 to the right branch. Traverse the Huffman tree and print each character with its corresponding Huffman code.

## Developed By

# Name: POOJA SRI P  
# Register No: 212224230197

## Program

```python
# Get the input String
input_string = "POOJA SRI P"

# Calculate frequency of occurrence
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1

# Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]

# Main function to implement Huffman coding
while len(nodes) > 1:
    nodes = sorted(nodes, key=lambda x: x[1])

    left = nodes.pop(0)
    right = nodes.pop(0)

    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

huffman_tree = nodes[0]

# Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):
        huffman_codes[tree[0]] = code
    else:
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

# Print the characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")

for char, code in huffman_codes.items():
    print(f"{char}        | {code}")
```

## Output

<img width="617" height="445" alt="image" src="https://github.com/user-attachments/assets/1197bd5e-f878-4cfc-b7b5-e386c16c93a2" />


### Print the characters and their Huffman codes

The program calculates the frequency of each character and generates a unique Huffman code based on its frequency.

```text
Character | Huffman Code
-------------------------
J         | 000
A         | 001
S         | 010
R         | 011
I         | 100
P         | 101
O         | 110
(space)   | 111
```

### Output Explanation

1. The input string is taken for Huffman coding.
2. The frequency of each character is calculated.
3. Huffman tree is constructed based on character frequencies.
4. Binary codes are generated for each character.
5. The characters and their corresponding Huffman codes are displayed.

## Applications

1. Data compression in files.
2. Image compression techniques.
3. Text compression.
4. File storage optimization.
5. Data transmission and communication systems.

## Advantages

1. Reduces the size of data.
2. Provides efficient lossless compression.
3. Uses shorter codes for frequently occurring characters.
4. Saves storage space.
5. Improves data transmission efficiency.

## Result

Thus, the Huffman coding algorithm was successfully implemented using Python programming to compress the data by generating variable-length binary codes based on the frequency of occurrence of characters.
