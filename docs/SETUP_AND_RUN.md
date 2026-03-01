# Setup and Run

## Prerequisites
- C++17 compatible compiler (`g++`, `clang++`, or equivalent)
- Terminal access

## Build
From repository root:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic src/main.cpp -o skyhigh
```

## Run
```bash
./skyhigh
```

## Example Inputs
You will be prompted for:
- login email/password
- profile details
- airplane details (id/model/price/area/date)
- schedule details (flight number/origin/destination/arrival/departure)
- optional meal and special requirement
- booking confirmation details

## Troubleshooting
- `g++: command not found`
  - Install build tools (`xcode-select --install` on macOS).
- `'ctime' file not found` (or other C++ standard headers missing)
  - Your Command Line Tools C++ headers are incomplete/corrupted.
  - Reinstall tools:
    - `sudo rm -rf /Library/Developer/CommandLineTools`
    - `xcode-select --install`
- Program appears to skip an input
  - Re-run and provide values when prompted; the program uses both numeric and line-based input.
- Binary permissions issue
  - Run `chmod +x ./skyhigh` and retry.
