import picamera
import numpy as np
import time
import cv2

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

# Initialize the Raspberry Pi Camera
with picamera.PiCamera() as camera:
    camera.resolution = (640, 480)  # Set the camera resolution as needed
    camera.framerate = 30  # Adjust the frame rate as needed

    # Wait for the camera to initialize
    time.sleep(2)

    # Capture a reference frame
    reference_frame = np.empty((480, 640, 3), dtype=np.uint8)
    camera.capture(reference_frame, 'bgr')
    cv2.imwrite('reference_frame.jpg', reference_frame)  # Save the reference frame if needed

    # Start capturing video
    start_time = time.time()
    while time.time() - start_time < 8:
        frame = np.empty((480, 640, 3), dtype=np.uint8)
        camera.capture(frame, 'bgr')

        # Preprocess the frame to highlight temperature differences and obtain a pixel value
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

# Close the OpenCV window
cv2.destroyAllWindows()
