def get_positive_float(prompt):
    """Prompts the user for input and ensures it is a positive number."""
    while True:
        try:
            value = float(input(prompt))
            if value <= 0:
                print("Error: Value must be greater than zero. Please try again.")
                continue
            return value
        except ValueError:
            print("Error: Invalid input. Please enter a valid number.")

def classify_bmi(bmi):
    """Classifies the BMI value into standard health categories."""
    if bmi < 18.5:
        return "Underweight"
    elif 18.5 <= bmi < 25.0:
        return "Normal weight"
    elif 25.0 <= bmi < 30.0:
        return "Overweight"
    else:
        return "Obese"

def main():
    print("=== Command-Line BMI Calculator ===")
    
    # Input validation for weight and height
    weight = get_positive_float("Enter your weight in kg (e.g., 70): ")
    height = get_positive_float("Enter your height in meters (e.g., 1.75): ")
    
    # BMI Formula: weight / (height^2)
    bmi = weight / (height ** 2)
    category = classify_bmi(bmi)
    
    # Display results rounded to 2 decimal places
    print("\n--- Results ---")
    print(f"Your BMI: {bmi:.2f}")
    print(f"Classification: {category}")
    print("===============")

if __name__ == "__main__":
    main()
