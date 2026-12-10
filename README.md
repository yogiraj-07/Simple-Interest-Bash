# Simple Interest Calculator (Bash)

A simple command-line calculator written in Bash that calculates simple interest and the total amount using the principal amount, annual rate of interest, and time period in years.

## Requirements

- Linux, macOS, or Windows with WSL/Git Bash.
- Bash shell.
- `bc` command-line calculator.

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/yogiraj-07/Simple-Interest-Bash.git
   cd Simple-Interest-Bash
   ```

2. Run the script:
   ```bash
   bash simple-interest.sh
   ```

   If needed, make it executable first:
   ```bash
   chmod +x simple-interest.sh
   ./simple-interest.sh
   ```

3. Enter the principal amount, rate of interest (in percent), and time period (in years) when prompted.

## Formula

Simple Interest = (Principal × Rate × Time) / 100

Total Amount = Principal + Simple Interest

## Example

For a principal of 1000, rate of 5%, and time of 2 years:

- Simple Interest: 100.00
- Total Amount: 1100.00

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
