# day2

import re
import hashlib
import secrets
import string
import ipaddress
import socket
from urllib.parse import urlparse
from datetime import datetime


# ==========================================
# CYBER SECURITY TOOLKIT
# Educational Ethical Hacking Project
# ==========================================

def banner():
    print("=" * 55)
    print("          CYBER SECURITY TOOLKIT")
    print("             ETHICAL HACKING")
    print("=" * 55)


# 1. PASSWORD STRENGTH CHECKER

def password_checker():
    password = input("\nEnter password to check: ")

    score = 0

    checks = [
        (len(password) >= 8, "At least 8 characters"),
        (bool(re.search(r"[A-Z]", password)), "Uppercase letter"),
        (bool(re.search(r"[a-z]", password)), "Lowercase letter"),
        (bool(re.search(r"[0-9]", password)), "Number"),
        (bool(re.search(r"[^A-Za-z0-9]", password)),
         "Special character")
    ]

    print("\nPassword Analysis:")

    for passed, description in checks:
        print(f"[{'✓' if passed else '✗'}] {description}")
        if passed:
            score += 1

    if score <= 2:
        strength = "WEAK"
    elif score <= 4:
        strength = "MEDIUM"
    else:
        strength = "STRONG"

    print(f"\nPassword Strength: {strength}")
    print(f"Score: {score}/5")


# 2. SECURE PASSWORD GENERATOR

def password_generator():
    try:
        length = int(input("\nPassword length: "))

        if length < 8 or length > 128:
            print("Choose a length between 8 and 128.")
            return

        characters = (
            string.ascii_letters +
            string.digits +
            string.punctuation
        )

        password = ''.join(
            secrets.choice(characters)
            for _ in range(length)
        )

        print("\nGenerated Password:")
        print(password)

    except ValueError:
        print("Please enter a valid number.")


# 3. SHA-256 TEXT HASH GENERATOR

def text_hash():
    text = input("\nEnter text to hash: ")

    result = hashlib.sha256(
        text.encode("utf-8")
    ).hexdigest()

    print("\nSHA-256 Hash:")
    print(result)


# 4. FILE INTEGRITY CHECKER

def file_hash():
    filename = input("\nEnter file path: ")

    try:
        sha256 = hashlib.sha256()

        with open(filename, "rb") as file:
            for chunk in iter(
                lambda: file.read(4096), b""
            ):
                sha256.update(chunk)

        print("\nFile SHA-256:")
        print(sha256.hexdigest())

    except FileNotFoundError:
        print("File not found.")

    except PermissionError:
        print("Permission denied.")


# 5. EMAIL VALIDATOR

def email_checker():
    email = input("\nEnter email address: ")

    pattern = r"^[\w.+-]+@[\w-]+\.[\w.-]+$"

    if re.match(pattern, email):
        print("Email format appears valid.")
    else:
        print("Invalid email format.")


# 6. URL SECURITY CHECKER

def url_checker():
    url = input("\nEnter URL (include https://): ")

    parsed = urlparse(url)

    if parsed.scheme not in ("http", "https"):
        print("Warning: Invalid or unsupported URL scheme.")
        return

    if not parsed.hostname:
        print("Invalid URL.")
        return

    print("\nURL Security Report")

    if parsed.scheme == "https":
        print("[+] HTTPS is enabled.")
    else:
        print("[!] HTTP connection is not encrypted.")

    suspicious_words = [
        "login", "verify", "password",
        "banking", "account", "free"
    ]

    if any(word in parsed.hostname.lower()
           for word in suspicious_words):
        print("[!] Suspicious keyword in hostname.")

    try:
        print("Hostname:", parsed.hostname.encode("idna").decode())
    except UnicodeError:
        print("[!] Unusual hostname encoding.")

    print("Note: This is a basic check, not a malware scan.")


# 7. IP ADDRESS VALIDATOR

def ip_checker():
    address = input("\nEnter an IP address: ")

    try:
        ip = ipaddress.ip_address(address)

        print("\nIP Address Information")
        print("IP:", ip)
        print("Version:", ip.version)
        print("Private:", ip.is_private)
        print("Loopback:", ip.is_loopback)
        print("Global:", ip.is_global)

    except ValueError:
        print("Invalid IP address.")


# 8. DOMAIN DNS LOOKUP

def dns_lookup():
    domain = input("\nEnter a domain name: ")

    try:
        result = socket.getaddrinfo(domain, None)

        addresses = sorted({
            item[4][0] for item in result
        })

        print("\nResolved IP Addresses:")

        for address in addresses:
            print(address)

    except socket.gaierror:
        print("Could not resolve domain.")


# 9. CYBERSECURITY TIPS

def security_tips():
    tips = [
        "Use unique passwords for every account.",
        "Enable two-factor authentication.",
        "Never share your OTP with anyone.",
        "Avoid clicking suspicious links.",
        "Keep your software updated.",
        "Use trusted Wi-Fi networks.",
        "Back up important files regularly.",
        "Never download unknown attachments.",
        "Use antivirus protection.",
        "Check website URLs before logging in."
    ]

    print("\nCYBERSECURITY SAFETY TIPS")

    for number, tip in enumerate(tips, 1):
        print(f"{number}. {tip}")


# 10. MAIN MENU

def main():
    while True:
        banner()

        print("""
[1] Password Strength Checker
[2] Password Generator
[3] SHA-256 Text Hash
[4] File Integrity Checker
[5] Email Validator
[6] URL Security Checker
[7] IP Address Validator
[8] DNS Lookup
[9] Cybersecurity Tips
[0] Exit
""")

        choice = input("Select an option: ")

        if choice == "1":
            password_checker()

        elif choice == "2":
            password_generator()

        elif choice == "3":
            text_hash()

        elif choice == "4":
            file_hash()

        elif choice == "5":
            email_checker()

        elif choice == "6":
            url_checker()

        elif choice == "7":
            ip_checker()

        elif choice == "8":
            dns_lookup()

        elif choice == "9":
            security_tips()

        elif choice == "0":
            print("\nThank you for using Cyber Security Toolkit!")
            break

        else:
            print("\nInvalid choice. Try again.")

        input("\nPress Enter to continue...")


if __name__ == "__main__":
    main()
