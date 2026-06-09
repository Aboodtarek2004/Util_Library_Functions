# 🛠️ Util Library Functions

A simple **C++ Utility Library** that contains helpful reusable functions for random generation, arrays, swapping values, text encryption, and more. 🚀

This project is useful for practicing C++ concepts and avoiding repeated helper code in future projects. 💻✨

---

## 📌 Features

✅ Generate random numbers
✅ Generate random characters
✅ Generate random words
✅ Generate random keys like `ABCD-EFGH-IJKL-MNOP`
✅ Fill arrays with random numbers
✅ Fill arrays with random words
✅ Fill arrays with random keys
✅ Swap values of different data types
✅ Shuffle integer and string arrays
✅ Generate tabs/spaces formatting
✅ Simple text encryption and decryption

---

## 📂 Project Structure

```bash
Util_Library_Functions/
│
├── Util_Library/
│   ├── clsUtil.h          # Main utility class
│   ├── clsUtil.cpp        # Utility class source file
│   └── Util_Library.cpp   # Example/test file
│
└── Util_Library.slnx      # Visual Studio solution
```

---

## 🧠 About `clsUtil`

`clsUtil` is a static utility class, which means you can call its functions directly without creating an object.

Example:

```cpp
clsUtil::RandomNumber(1, 10);
clsUtil::GenerateKey(clsUtil::MixChars);
clsUtil::EncryptText("Hello", 2);
```

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Aboodtarek2004/Util_Library_Functions.git
```

### 2️⃣ Open the Project

Open the solution file in **Visual Studio**:

```bash
Util_Library.slnx
```

### 3️⃣ Run the Project

Build and run the project from Visual Studio. ✅

---

## 🧪 Example Usage

```cpp
#include <iostream>
#include "clsUtil.h"

using namespace std;

int main()
{
    clsUtil::Srand();

    cout << "Random Number: ";
    cout << clsUtil::RandomNumber(1, 10) << endl;

    cout << "Random Character: ";
    cout << clsUtil::GetRandomCharacter(clsUtil::CapitalLetter) << endl;

    cout << "Random Word: ";
    cout << clsUtil::GenerateWord(clsUtil::MixChars, 8) << endl;

    cout << "Random Key: ";
    cout << clsUtil::GenerateKey(clsUtil::MixChars) << endl;

    return 0;
}
```

---

## 🔑 Random Key Example

```cpp
cout << clsUtil::GenerateKey(clsUtil::CapitalLetter);
```

Example output:

```bash
QWER-TYUI-ASDF-GHJK
```

---

## 🔐 Encryption Example

```cpp
string text = "Abood";
short key = 2;

string encrypted = clsUtil::EncryptText(text, key);
string decrypted = clsUtil::DecryptText(encrypted, key);

cout << encrypted << endl;
cout << decrypted << endl;
```

---

## 🧰 Available Functions

| Function                               | Description                          |
| -------------------------------------- | ------------------------------------ |
| `Srand()`                              | Seeds the random number generator    |
| `RandomNumber(From, To)`               | Generates a random number in a range |
| `GetRandomCharacter(CharType)`         | Generates a random character         |
| `GenerateWord(CharType, Length)`       | Generates a random word              |
| `GenerateKey(CharType)`                | Generates a formatted random key     |
| `GenerateKeys(NumberOfKeys, CharType)` | Prints multiple random keys          |
| `FillArrayWithRandomNumbers()`         | Fills an array with random numbers   |
| `FillArrayWithRandomWords()`           | Fills an array with random words     |
| `FillArrayWithRandomKeys()`            | Fills an array with random keys      |
| `Swap()`                               | Swaps two values                     |
| `ShuffleArray()`                       | Shuffles array elements              |
| `Tabs()`                               | Generates tab spacing                |
| `EncryptText()`                        | Encrypts text using a simple key     |
| `DecryptText()`                        | Decrypts text using a simple key     |

---

## 🏗️ Built With

* C++ 🧑‍💻
* Visual Studio 🟣

---

## 📚 Purpose

This project was created to practice C++ and build a reusable utility library that can be used in different programs.
It is a small but useful collection of helper functions for learning and future projects. 🌟

---

## 👨‍💻 Author

**Abood Tarek**

GitHub: [@Aboodtarek2004](https://github.com/Aboodtarek2004)

---

## ⭐ Support

If you like this project, give it a star ⭐
It helps a lot and motivates me to build more projects. 🚀
