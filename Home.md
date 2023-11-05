import cv2
import numpy as np
import time

known_temperatures = [40, 50, 60]
pixel_values = [100, 150, 200]
emissivity = 0.95

calibration_mapping = np.polyfit(pixel_values, known_temperatures, 1)

def apply_calibration(pixel_value):

    temperature_celsius = np.polyval(calibration_mapping, pixel_value)
    return temperature_celsius

def celsius_to_fahrenheit(temperature_celsius):

    temperature_fahrenheit = (temperature_celsius * 9 / 5) + 32
    return temperature_fahrenheit
cap = cv2.VideoCapture(0)
ret, reference_frame = cap.read()

start_time = time.time()
while time.time() - start_time < 8:
    ret, frame = cap.read()
    processed_frame = cv2.absdiff(reference_frame, frame)
    processed_pixel_value = np.mean(processed_frame)  
    # Apply the calibration mapping to estimate temperature in Celsius
    estimated_temperature_celsius = apply_calibration(processed_pixel_value)

    # Convert Celsius to Fahrenheit
    estimated_temperature_fahrenheit = celsius_to_fahrenheit(estimated_temperature_celsius)

    # Display the estimated temperature in Fahrenheit
    print(f"Estimated Temperature: {estimated_temperature_fahrenheit} °F")

    # Add a bounding box around the region where you are measuring the temperature
    # Define the coordinates for the top-left and bottom-right corners of the bounding box
    # Replace these coordinates with your actual values
    x, y, w, h = 100, 100, 200, 200  # Example coordinates
    cv2.rectangle(frame, (x, y), (x + w, y + h), (0, 255, 0), 2)  # Green rectangle

    # Display the frame with the bounding box
    cv2.imshow("Temperature Measurement", frame)


    # Exit the loop by pressing the 'q' key
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Release the camera
cap.release()
cv2.destroyAllWindows()
