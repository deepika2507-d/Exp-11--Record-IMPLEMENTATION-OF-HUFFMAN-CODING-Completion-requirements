# Exp-11--Record-IMPLEMENTATION-OF-HUFFMAN-CODING-Completion-requirements
Huffman Coding

Aim
To implement Huffman coding to compress the data using Python programming.

Software Used
Anaconda – Python 3.7
Jupyter Notebook / VS Code
Python
NumPy
Algorithm
Step 1: Get the input string from the user or initialize a sample string.

Step 2: Calculate the frequency of occurrence of each character in the input string.

Step 3: Create tree nodes for each character along with its corresponding frequency.

Step 4: Sort the nodes based on their frequency and combine the two nodes having the smallest frequencies to construct the Huffman tree. Repeat this process until a single tree is formed.

Step 5: Generate Huffman codes by assigning 0 to the left branch and 1 to the right branch. Traverse the Huffman tree and print each character with its corresponding Huffman code.

Developed By
Name: DEEPIKA V
Register No: 212224240030
Program
```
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

Output:


<img width="234" height="181" alt="image" src="https://github.com/user-attachments/assets/537c2b93-9af2-4b4e-b951-7593d45852a3" />



Print the characters and their Huffman codes
The program calculates the frequency of each character and generates a unique Huffman code based on its frequency.

Character | Huffman Code
-------------------------
    D    |    000
    P    |    001
    I    |    010
    K    |    011
    A    |    100
         |    101
    V    |    110
    E    |    111



Output Explanation

The input string is taken for Huffman coding.
The frequency of each character is calculated.
Huffman tree is constructed based on character frequencies.
Binary codes are generated for each character.
The characters and their corresponding Huffman codes are displayed.

Applications

Data compression in files.
Image compression techniques.
Text compression.
File storage optimization.
Data transmission and communication systems.

Advantages

Reduces the size of data.
Provides efficient lossless compression.
Uses shorter codes for frequently occurring characters.
Saves storage space.
Improves data transmission efficiency.

Result

Thus, the Huffman coding algorithm was successfully implemented using Python programming to compress the data by generating variable-length binary codes based on the frequency of occurrence of characters.
