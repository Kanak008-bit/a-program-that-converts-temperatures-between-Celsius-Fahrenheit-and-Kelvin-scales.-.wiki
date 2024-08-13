Welcome to the a-program-that-converts-temperatures-between-Celsius-Fahrenheit-and-Kelvin-scales.- wiki!
def celsius_to_fahrenheit(celsius):
    return (celsius * 9/5) + 32

def celsius_to_kelvin(celsius):
    return celsius + 273.15

def fahrenheit_to_celsius(fahrenheit):
    return (fahrenheit - 32) * 5/9

def fahrenheit_to_kelvin(fahrenheit):
    celsius = fahrenheit_to_celsius(fahrenheit)
    return celsius_to_kelvin(celsius)

def kelvin_to_celsius(kelvin):
    return kelvin - 273.15

def kelvin_to_fahrenheit(kelvin):
    celsius = kelvin_to_celsius(kelvin)
    return celsius_to_fahrenheit(celsius)

def main():
    print("Temperature Converter")
    print("Choose the input unit:")
    print("1. Celsius")
    print("2. Fahrenheit")
    print("3. Kelvin")
    
    unit_choice = input("Enter the number of the unit you are using (1/2/3): ")

    if unit_choice not in ['1', '2', '3']:
        print("Invalid choice. Please select 1, 2, or 3.")
        return

    temperature = float(input("Enter the temperature value: "))

    if unit_choice == '1':  # Celsius
        celsius = temperature
        fahrenheit = celsius_to_fahrenheit(celsius)
        kelvin = celsius_to_kelvin(celsius)
        print(f"{celsius} °C = {fahrenheit} °F")
        print(f"{celsius} °C = {kelvin} K")
    
    elif unit_choice == '2':  # Fahrenheit
        fahrenheit = temperature
        celsius = fahrenheit_to_celsius(fahrenheit)
        kelvin = fahrenheit_to_kelvin(fahrenheit)
        print(f"{fahrenheit} °F = {celsius} °C")
        print(f"{fahrenheit} °F = {kelvin} K")
    
    elif unit_choice == '3':  # Kelvin
        kelvin = temperature
        celsius = kelvin_to_celsius(kelvin)
        fahrenheit = kelvin_to_fahrenheit(kelvin)
        print(f"{kelvin} K = {celsius} °C")
        print(f"{kelvin} K = {fahrenheit} °F")

if __name__ == "__main__":
    main()
