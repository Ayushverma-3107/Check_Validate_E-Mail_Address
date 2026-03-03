# Email Address Validator

A simple Python script that validates email addresses using regular expressions.

## Description

This project provides a straightforward email validation tool that checks whether a given email address follows the standard email format using a regex pattern.

## Requirements

- Python 3.x

No external dependencies are required - this project uses only Python's built-in `re` module.

## Usage

1. Run the script:
   
```
bash
   python app.py
   
```

2. Enter an email address when prompted

3. The script will display whether the email address is valid or invalid

## How It Works

The validator uses the following regex pattern:

```
^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$
```

This pattern validates:
- **Local part** (before @): Letters, numbers, dots, underscores, percent signs, plus or minus signs
- **@ symbol**: Required separator
- **Domain part** (after @): Letters, numbers, dots, or hyphens
- **Top-level domain**: At least 2 letters (e.g., .com, .org, .net)

## Example Output

```
Enter an email address: test@example.com
Valid email address.
```

```
Enter an email address: invalid-email
Invalid email address.
```

## License

MIT License
