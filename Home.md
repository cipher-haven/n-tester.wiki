# Welcome to the N-Tester Wiki

This wiki provides documentation for the N-Tester script, which performs a network speed test, measuring download and upload speeds, as well as ping latency.

## Pages

- [Features](https://github.com/cipher-haven/n-tester/wiki/Features)
- [Installation](https://github.com/cipher-haven/n-tester/wiki/Installation)
- [Usage](https://github.com/cipher-haven/n-tester/wiki/Usage)
- [Example Usage](https://github.com/cipher-haven/n-tester/wiki/Output)



# Features

The N-Tester script offers the following features:

- **Speed Testing**: Measures download and upload speeds in Mbps.
- **Ping Measurement**: Reports the network latency in milliseconds.
- **Continuous Testing**: Repeats the test every 15 seconds, with an option to stop the test with a keyboard interrupt.

# Installation

To use the N-Tester script, you need to install the required libraries. Follow these steps:

1. Clone this repository:

   ```bash
   git clone https://github.com/cipher-haven/n-tester.git
   cd n-tester

Install the required libraries using pip:


<code> pip install speedtest-cli tqdm colorama </code>


# Usage

To run the N-Tester script, follow these steps:

1. Navigate to the directory containing the script:

   ```bash
   cd n-tester

Run the script:

 <code> python n-tester.py </code>


# Output

When you run the script, you should see an output similar to the following:

```plaintext
_____   __              ________           _____
___  | / /              ___  __/_____________  /_____________
__   |/ /  ________     __  /  _  _ \_  ___/  __/  _ \_  ___/
_  /|  /   _/_____/     _  /   /  __/(__  )/ /_ /  __/  /
/_/ |_/                 /_/    \___//____/ \__/ \___//_/

                 >>Made by Cipher Haven<<

Testing download speed...
Download Speed: 45.67 Mbps
Upload Speed: 12.34 Mbps
Ping: 23 ms
----------------------------------------
