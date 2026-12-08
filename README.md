# Password_checker
#Interactive Python password validator using re to enforce minimum length, uppercase characters, digits, and special symbols.
import re

def check_pass_strong(password):
    if len(password) < 8:
        return "too short!"
    if not re.search(r"[A-Z]", password):
        return "Enter at least one capital letter!"
    if not re.search(r"[@,#,₹,&,/]", password):
        return "add a special character!"
    if not re.search(r"[0-9]", password):
        return "add a number!"
    return "strong password!"

while True:
    pwd = input("Enter a password (or type 'exit' to quit): ")
    if pwd.lower() == 'exit':
        break
    result = check_pass_strong(pwd)
    print(f"Result: {result}")
    if result == "strong password!":
        break                                                
