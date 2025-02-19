# # Project 1
## ## MRI preprocessing

***

# LC mask creation in MNI space
      `python
       import os
       import numpy as np
       import nibabel as nib
       from skimage.filters import threshold_otsu

       input_dir = "/Volumes/OlgaDrive/PhD/NEW_PIPELINE/ManSeg_processing/MNINorm_Space"
       output_dir = os.path.join(input_dir, "Processed")
       os.makedirs(output_dir, exist_ok=True)

       nifti_files = [f for f in os.listdir(input_dir) if f.endswith(".nii")]
       if not nifti_files:
       raise FileNotFoundError("No NIfTI files found in the specified directory.")
       print(f"Processing {len(nifti_files)} NIfTI files...")

       first_img_path = os.path.join(input_dir, nifti_files[0])
       first_img = nib.load(first_img_path)
       image_shape = first_img.shape
       all_images = np.zeros(image_shape, dtype=np.float32)

       for i, file_name in enumerate(nifti_files):
           file_path = os.path.join(input_dir, file_name)
           try:
               img = nib.load(file_path)
               img_data = img.get_fdata()
           except Exception as e:
               print(f"Error loading file: {file_name}. Skipping. Error: {e}")
               continue
    
           bin_img = (img_data > 0).astype(np.float32)

           bin_img_nii = nib.Nifti1Image(bin_img, affine=img.affine, header=img.header)
           bin_img_path = os.path.join(output_dir, f"{os.path.splitext(file_name)[0]}_binarized.nii")
           nib.save(bin_img_nii, bin_img_path)

           all_images += bin_img

       average_image = all_images / len(nifti_files)

       avg_img_nii = nib.Nifti1Image(average_image, affine=first_img.affine, header=first_img.header)
       avg_img_path = os.path.join(output_dir, "average_image.nii")
       nib.save(avg_img_nii, avg_img_path)
       print(f"Averaged image saved to: {avg_img_path}")

       flat_avg = average_image.flatten()
       otsu_thresh = threshold_otsu(flat_avg)
       print(f"Otsu threshold: {otsu_thresh:.4f}")

       otsu_binarized_image = (average_image > otsu_thresh).astype(np.uint8)

       otsu_img_nii = nib.Nifti1Image(otsu_binarized_image, affine=first_img.affine, header=first_img.header)
       otsu_img_path = os.path.join(output_dir, "otsu_binarized_image.nii")
       nib.save(otsu_img_nii, otsu_img_path)
       print(f"Otsu-binarized image saved to: {otsu_img_path}")

       print("Processing complete.")`

## Figure of threshold
       `python
       import os
       import numpy as np
       import nibabel as nib
       import matplotlib.pyplot as plt
       from skimage.filters import threshold_otsu

       input_dir = "/Volumes/OlgaDrive/PhD/NEW_PIPELINE/ManSeg_processing/MNINorm_Space"
       output_dir = os.path.join(input_dir, "Processed")
       avg_img_path = os.path.join(output_dir, "average_image.nii")

       avg_img = nib.load(avg_img_path)
       avg_data = avg_img.get_fdata()

       flat_avg = avg_data.flatten()

       nonzero_voxels = flat_avg[flat_avg > 0]

       otsu_thresh = threshold_otsu(nonzero_voxels)
       mean_thresh = np.mean(nonzero_voxels)
       median_thresh = np.median(nonzero_voxels)
       fixed_thresh = 0.1  # Example fixed threshold

       plt.figure(figsize=(10, 6))

       plt.hist(nonzero_voxels, bins=100, alpha=0.6, color='blue', label='Voxel Intensities')

       plt.axvline(otsu_thresh, color='red', linestyle='--', linewidth=2, label=f"Otsu Threshold: {otsu_thresh:.4f}")
       plt.axvline(mean_thresh, color='green', linestyle='--', linewidth=2, label=f"Mean Threshold: {mean_thresh:.4f}")
       plt.axvline(median_thresh, color='orange', linestyle='--', linewidth=2, label=f"Median Threshold: {median_thresh:.4f}")
       plt.axvline(fixed_thresh, color='purple', linestyle='--', linewidth=2, label=f"Fixed Threshold: {fixed_thresh:.4f}")

       plt.title("Comparison of Threshold Strategies", fontsize=16)
       plt.xlabel("Voxel Intensity", fontsize=14)
       plt.ylabel("Frequency", fontsize=14)
       plt.legend(fontsize=12)
       plt.grid(True)
       plt.tight_layout()

       plot_path = os.path.join(output_dir, "threshold_comparison_plot.png")
       plt.savefig(plot_path)
       plt.show()

       print(f"Threshold comparison plot saved to: {plot_path}")`

***

## Adding a 7th tissue class into a TPM
       `python
       import nibabel as nib
       import numpy as np
       from nibabel.processing import resample_from_to
       from nibabel.orientations import aff2axcodes, apply_orientation

       atlas_path = "/Volumes/OlgaDrive/PhD/Olga_Backup/Feb_TPMs/LREN_TPM/LREN_FINAL4TPM.nii"
       tpm_template = "/Volumes/OlgaDrive/PhD/Olga_Backup/Feb_TPMs/LREN_TPM/resampled_enhanced_TPM_{:05d}.nii"
       save_template = "/Volumes/OlgaDrive/PhD/Olga_Backup/Feb_TPMs/LREN_TPM/adjusted_TPM_{:05d}.nii"

       reference_nii = nib.load(tpm_template.format(1))
       reference_affine = reference_nii.affine
       reference_shape = reference_nii.shape
       reference_orientation = aff2axcodes(reference_affine)

       atlas_nii = nib.load(atlas_path)
       atlas_resampled_nii = resample_from_to(atlas_nii, (reference_shape, reference_affine), order=0)

       resampled_atlas_path = "/Volumes/OlgaDrive/PhD/Olga_Backup/Feb_TPMs/LREN_TPM/resampled_atlas.nii"
       nib.save(atlas_resampled_nii, resampled_atlas_path)
       print(f"Resampled atlas saved at {resampled_atlas_path}")

       assert atlas_resampled_nii.shape == reference_shape, "Resampled atlas shape does not match TPM shape."
       atlas_resampled = atlas_resampled_nii.get_fdata()

       tpm_orientation = aff2axcodes(reference_affine)
       atlas_orientation = aff2axcodes(atlas_resampled_nii.affine)
       if atlas_orientation != tpm_orientation:
           atlas_resampled = apply_orientation(atlas_resampled, atlas_resampled_nii.affine)

       tpm_data = []
       for i in range(1, 7):
           tpm_path = tpm_template.format(i)
           tpm_nii = nib.load(tpm_path)
           tpm_data.append(tpm_nii.get_fdata())

       tpm_data = np.array(tpm_data)  # Shape (6, X, Y, Z)
       assert tpm_data.shape[1:] == reference_shape, "TPM shape mismatch after loading."

       atlas_resampled = np.clip(atlas_resampled, 0, 1)

       adjusted_tpm_data = np.copy(tpm_data)
       mask_atlas = atlas_resampled > 0

       for i in range(6):
           adjusted_tpm_data[i][mask_atlas] *= (1 - atlas_resampled[mask_atlas])

       total_tpm_values = np.sum(adjusted_tpm_data, axis=0) + atlas_resampled
       total_tpm_values = np.clip(total_tpm_values, 1e-6, None)
       scaling_factor = 1 / total_tpm_values

       for i in range(6):
           adjusted_tpm_data[i] *= scaling_factor
       atlas_resampled *= scaling_factor

       adjusted_tpm_data = np.clip(adjusted_tpm_data, 0, 1)
       atlas_resampled = np.clip(atlas_resampled, 0, 1)

       for i in range(6):
           adjusted_nii = nib.Nifti1Image(adjusted_tpm_data[i], affine=reference_affine, header=reference_nii.header)
           nib.save(adjusted_nii, save_template.format(i + 1))

       atlas_adjusted_nii = nib.Nifti1Image(atlas_resampled, affine=reference_affine, header=reference_nii.header)
       nib.save(atlas_adjusted_nii, save_template.format(7))`

### Yet when two sides handled differently, we want to use this code:
       `python
       import nibabel as nib
       import numpy as np
       from nibabel.processing import resample_from_to
       from nibabel.orientations import aff2axcodes, apply_orientation

       atlas_left_path = "/Volumes/OlgaDrive/PhD/Olga_Backup/Feb_TPMs/Tona_TPM/TonaL_FINAL4TPM.nii"
       atlas_right_path = "/Volumes/OlgaDrive/PhD/Olga_Backup/Feb_TPMs/Tona_TPM/TonaR_FINAL4TPM.nii"
       tpm_template = "/Volumes/OlgaDrive/PhD/Olga_Backup/Feb_TPMs/Tona_TPM/resampled_enhanced_TPM_{:05d}.nii"
       save_template = "/Volumes/OlgaDrive/PhD/Olga_Backup/Feb_TPMs/Tona_TPM/adjusted_TPM_{:05d}.nii"

       reference_nii = nib.load(tpm_template.format(1))
       reference_affine = reference_nii.affine
       reference_shape = reference_nii.shape
       reference_orientation = aff2axcodes(reference_affine)

       atlas_left_nii = nib.load(atlas_left_path)
       atlas_right_nii = nib.load(atlas_right_path)
       atlas_left_resampled = resample_from_to(atlas_left_nii, (reference_shape, reference_affine), order=0).get_fdata()
       atlas_right_resampled = resample_from_to(atlas_right_nii, (reference_shape, reference_affine), order=0).get_fdata()

       atlas_resampled = np.clip(atlas_left_resampled + atlas_right_resampled, 0, 1)

       resampled_atlas_path = "/Volumes/OlgaDrive/PhD/Olga_Backup/Feb_TPMs/Tona_TPM/resampled_atlas.nii"
       nib.save(nib.Nifti1Image(atlas_resampled, affine=reference_affine), resampled_atlas_path)
       print(f"Resampled merged atlas saved at {resampled_atlas_path}")

       tpm_data = []
       for i in range(1, 7):
           tpm_path = tpm_template.format(i)
           tpm_nii = nib.load(tpm_path)
           tpm_data.append(tpm_nii.get_fdata())

       tpm_data = np.array(tpm_data)  # Shape (6, X, Y, Z)
       assert tpm_data.shape[1:] == reference_shape, "TPM shape mismatch after loading."

       atlas_resampled = np.clip(atlas_resampled, 0, 1)

       adjusted_tpm_data = np.copy(tpm_data)
       mask_atlas = atlas_resampled > 0

       for i in range(6):
           adjusted_tpm_data[i][mask_atlas] *= (1 - atlas_resampled[mask_atlas])

       total_tpm_values = np.sum(adjusted_tpm_data, axis=0) + atlas_resampled
       total_tpm_values = np.clip(total_tpm_values, 1e-6, None)
       scaling_factor = 1 / total_tpm_values

       for i in range(6):
           adjusted_tpm_data[i] *= scaling_factor
       atlas_resampled *= scaling_factor

       adjusted_tpm_data = np.clip(adjusted_tpm_data, 0, 1)
       atlas_resampled = np.clip(atlas_resampled, 0, 1)

       for i in range(6):
           adjusted_nii = nib.Nifti1Image(adjusted_tpm_data[i], affine=reference_affine, header=reference_nii.header)
           nib.save(adjusted_nii, save_template.format(i + 1))

       atlas_adjusted_nii = nib.Nifti1Image(atlas_resampled, affine=reference_affine, header=reference_nii.header)
       nib.save(atlas_adjusted_nii, save_template.format(7))`
