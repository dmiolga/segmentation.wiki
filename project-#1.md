# Project 1
## MRI preprocessing




## LC mask creation in MNI space
python
`import os
import numpy as np
import nibabel as nib
from skimage.filters import threshold_otsu

# Paths
input_dir = "/Volumes/OlgaDrive/PhD/NEW_PIPELINE/ManSeg_processing/MNINorm_Space"
output_dir = os.path.join(input_dir, "Processed")
os.makedirs(output_dir, exist_ok=True)

# Get list of NIfTI files
nifti_files = [f for f in os.listdir(input_dir) if f.endswith(".nii")]
if not nifti_files:
    raise FileNotFoundError("No NIfTI files found in the specified directory.")
print(f"Processing {len(nifti_files)} NIfTI files...")

# Initialize variables for averaging
first_img_path = os.path.join(input_dir, nifti_files[0])
first_img = nib.load(first_img_path)
image_shape = first_img.shape
all_images = np.zeros(image_shape, dtype=np.float32)

# Step 1: Binarize images and accumulate for averaging
for i, file_name in enumerate(nifti_files):
    file_path = os.path.join(input_dir, file_name)
    try:
        img = nib.load(file_path)
        img_data = img.get_fdata()
    except Exception as e:
        print(f"Error loading file: {file_name}. Skipping. Error: {e}")
        continue
    
    # Binarize image
    bin_img = (img_data > 0).astype(np.float32)
    
    # Save binarized image
    bin_img_nii = nib.Nifti1Image(bin_img, affine=img.affine, header=img.header)
    bin_img_path = os.path.join(output_dir, f"{os.path.splitext(file_name)[0]}_binarized.nii")
    nib.save(bin_img_nii, bin_img_path)
    
    # Accumulate for averaging
    all_images += bin_img

# Step 2: Average the binarized images
average_image = all_images / len(nifti_files)

# Save the averaged image
avg_img_nii = nib.Nifti1Image(average_image, affine=first_img.affine, header=first_img.header)
avg_img_path = os.path.join(output_dir, "average_image.nii")
nib.save(avg_img_nii, avg_img_path)
print(f"Averaged image saved to: {avg_img_path}")

# Step 3: Apply Otsu threshold
flat_avg = average_image.flatten()
otsu_thresh = threshold_otsu(flat_avg)
print(f"Otsu threshold: {otsu_thresh:.4f}")

# Binarize the averaged image using the Otsu threshold
otsu_binarized_image = (average_image > otsu_thresh).astype(np.uint8)

# Save the Otsu-thresholded image
otsu_img_nii = nib.Nifti1Image(otsu_binarized_image, affine=first_img.affine, header=first_img.header)
otsu_img_path = os.path.join(output_dir, "otsu_binarized_image.nii")
nib.save(otsu_img_nii, otsu_img_path)
print(f"Otsu-binarized image saved to: {otsu_img_path}")

print("Processing complete.")`

## Figure of threshold
`import os
import numpy as np
import nibabel as nib
import matplotlib.pyplot as plt
from skimage.filters import threshold_otsu

# Paths
input_dir = "/Volumes/OlgaDrive/PhD/NEW_PIPELINE/ManSeg_processing/MNINorm_Space"
output_dir = os.path.join(input_dir, "Processed")
avg_img_path = os.path.join(output_dir, "average_image.nii")

# Load the averaged image
avg_img = nib.load(avg_img_path)
avg_data = avg_img.get_fdata()

# Flatten the averaged image data
flat_avg = avg_data.flatten()

# Remove zeros (background) for better visualization
nonzero_voxels = flat_avg[flat_avg > 0]

# Calculate thresholds
otsu_thresh = threshold_otsu(nonzero_voxels)
mean_thresh = np.mean(nonzero_voxels)
median_thresh = np.median(nonzero_voxels)
fixed_thresh = 0.1  # Example fixed threshold

# Plotting
plt.figure(figsize=(10, 6))

# Histogram of voxel intensities
plt.hist(nonzero_voxels, bins=100, alpha=0.6, color='blue', label='Voxel Intensities')

# Add vertical lines for thresholds
plt.axvline(otsu_thresh, color='red', linestyle='--', linewidth=2, label=f"Otsu Threshold: {otsu_thresh:.4f}")
plt.axvline(mean_thresh, color='green', linestyle='--', linewidth=2, label=f"Mean Threshold: {mean_thresh:.4f}")
plt.axvline(median_thresh, color='orange', linestyle='--', linewidth=2, label=f"Median Threshold: {median_thresh:.4f}")
plt.axvline(fixed_thresh, color='purple', linestyle='--', linewidth=2, label=f"Fixed Threshold: {fixed_thresh:.4f}")

# Plot details
plt.title("Comparison of Threshold Strategies", fontsize=16)
plt.xlabel("Voxel Intensity", fontsize=14)
plt.ylabel("Frequency", fontsize=14)
plt.legend(fontsize=12)
plt.grid(True)
plt.tight_layout()

# Save and show the plot
plot_path = os.path.join(output_dir, "threshold_comparison_plot.png")
plt.savefig(plot_path)
plt.show()

print(f"Threshold comparison plot saved to: {plot_path}")`