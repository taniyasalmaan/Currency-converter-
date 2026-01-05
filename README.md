# Currency-converter-
# Currency Converter using fixed rates

def convert_currency(amount, from_currency, to_currency):
    # Fixed exchange rates (base: INR)
    rates = {
        "INR": 1,
        "USD": 83,
        "EUR": 90
    }

    # Convert source currency to INR
    amount_in_inr = amount * rates[from_currency]

    # Convert INR to target currency
    converted_amount = amount_in_inr / rates[to_currency]

    return converted_amount


# User Input
amount = float(input("Enter amount: "))
from_currency = input("From currency (INR/USD/EUR): ").upper()
to_currency = input("To currency (INR/USD/EUR): ").upper()

# Conversion
result = convert_currency(amount, from_currency, to_currency)

# Output
print(f"{amount} {from_currency} = {result:.2f} {to_currency}")
