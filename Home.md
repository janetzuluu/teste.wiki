import subprocess
import picamera
import numpy as np
import cv2

# Capture video using libcamera-vid command
video_command = "libcamera-vid --width 1920 --height 1080 --framerate 50 -o -"

# Execute the libcamera-vid command and capture its output
proc = subprocess.Popen(video_command, shell=True, stdout=subprocess.PIPE)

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

# Initialize the OpenCV window
cv2.namedWindow("Temperature Measurement")

while True:
    # Read a frame from the video stream
    raw_frame = proc.stdout.read(1920 * 1080 * 3)
    frame = np.fromstring(raw_frame, dtype=np.uint8).reshape((1080, 1920, 3))

    # Preprocess the frame to highlight temperature differences and obtain a pixel value
    processed_frame = frame  # Replace with your frame preprocessing as needed
    processed_pixel_value = np.mean(processed_frame)

    # Apply the calibration mapping to estimate temperature in Celsius
    estimated_temperature_celsius = apply_calibration(processed_pixel_value)

    # Convert Celsius to Fahrenheit
    estimated_temperature_fahrenheit = celsius_to_fahrenheit(estimated_temperature_celsius)

    # Display the estimated temperature in Fahrenheit
    print(f"Estimated Temperature: {estimated_temperature_fahrenheit} °F")

    # Show the frame
    cv2.imshow("Temperature Measurement", frame)

    # Exit the loop by pressing the 'q' key
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Close the OpenCV window
cv2.destroyAllWindows()
