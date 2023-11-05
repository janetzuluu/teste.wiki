import subprocess

# Define the base output filename and directory
base_filename = "image"
output_directory = "/path/to/save/images"  # Replace with your desired directory

# Define the number of images to capture
num_images = 4

# Run libcamera-vid to capture images
for i in range(1, num_images + 1):
    # Construct the output filename
    output_filename = f"{base_filename}_{i}.jpg"
    output_path = f"{output_directory}/{output_filename}"

    # Define the libcamera-vid command
    command = [
        "libcamera-vid",
        "--width", "1920",
        "--height", "1080",
        "--framerate", "50",
        "-o", "50fps.h264",
        "--capture-stills", "1",
        "--output", output_path  # Specify the output filename
    ]

    # Run the command to capture a single image
    try:
        subprocess.run(command, check=True, text=True)
        print(f"Image {i} captured and saved as {output_filename}")
    except subprocess.CalledProcessError as e:
        print(f"Error capturing image {i}: {e}")
