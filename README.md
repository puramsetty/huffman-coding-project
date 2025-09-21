import heapq
from collections import defaultdict, Counter

# Node class for Huffman Tree
class Node:
    def __init__(self, char, freq):
        self.char = char
        self.freq = freq
        self.left = None
        self.right = None
    
    # For priority queue comparison
    def __lt__(self, other):
        return self.freq < other.freq

# Build Huffman Tree
def build_huffman_tree(data):
    freq_dict = Counter(data)
    heap = [Node(char, freq) for char, freq in freq_dict.items()]
    heapq.heapify(heap)
    
    while len(heap) > 1:
        node1 = heapq.heappop(heap)
        node2 = heapq.heappop(heap)
        merged = Node(None, node1.freq + node2.freq)
        merged.left = node1
        merged.right = node2
        heapq.heappush(heap, merged)
    
    return heap[0]

# Generate Huffman Codes
def generate_codes(node, prefix="", code_dict=None):
    if code_dict is None:
        code_dict = {}
    if node is not None:
        if node.char is not None:
            code_dict[node.char] = prefix
        generate_codes(node.left, prefix + "0", code_dict)
        generate_codes(node.right, prefix + "1", code_dict)
    return code_dict

# Encode text
def huffman_encode(data, code_dict):
    return "".join(code_dict[char] for char in data)

# Decode text
def huffman_decode(encoded_data, root):
    decoded = ""
    current = root
    for bit in encoded_data:
        if bit == "0":
            current = current.left
        else:
            current = current.right
        if current.char is not None:
            decoded += current.char
            current = root
    return decoded

# Compression Ratio
def compression_ratio(original, encoded):
    return len(original) * 8 / len(encoded)  # 8 bits per char

# Main function
if __name__ == "__main__":
    print("==== Huffman Coding Simulation ====")
    text = input("Enter text to compress: ")
    
    # Build Huffman Tree
    root = build_huffman_tree(text)
    
    # Generate codes
    codes = generate_codes(root)
    print("\nHuffman Codes for characters:")
    for char, code in codes.items():
        print(f"{repr(char)} : {code}")
    
    # Encode
    encoded_text = huffman_encode(text, codes)
    print("\nEncoded binary string:")
    print(encoded_text)
    
    # Decode
    decoded_text = huffman_decode(encoded_text, root)
    print("\nDecoded text:")
    print(decoded_text)
    
    # Analysis
    ratio = compression_ratio(text, encoded_text)
    print(f"\nOriginal size: {len(text) * 8} bits")
    print(f"Compressed size: {len(encoded_text)} bits")
    print(f"Compression Ratio: {ratio:.2f}")
    
    # Check correctness
    if text == decoded_text:
        print("\n✅ Decoding successful, original text recovered!")
    else:
        print("\n❌ Decoding failed, mismatch detected.")

