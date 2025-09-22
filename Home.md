Welcome to the gradio-photomosaic-app wiki!

Algorithm Implementation: 
The photomosaic generator implements a comprehensive four-stage pipeline for converting input images into tile-based artistic representations:
-	Color Quantization: The input image undergoes uniform color quantization where the RGB color space (0-255) is divided into discrete levels. For 16-level quantization, each color channel is mapped to 16 distinct values, effectively reducing the color palette from 16.7 million to 4,096 possible colors. This preprocessing step ensures consistent color matching between input regions and available tiles.
-	Grid Division: The quantized image is systematically divided into a regular grid structure using efficient NumPy array reshaping operations. The implementation supports three grid configurations: 16×16 (256 tiles), 32×32 (1,024 tiles), and 64×64 (4,096 tiles), with automatic cropping to ensure exact divisibility.
-	Tile Matching: Each grid cell's average RGB color is computed using vectorized NumPy operations. The system then employs SciPy's optimized cdist function to calculate Euclidean distances between grid cell colors and all available tile colors simultaneously, followed by vectorized argmin operations to identify optimal matches.
-	Mosaic Assembly: The final photomosaic is constructed by replacing each grid cell with its corresponding best-match tile image, utilizing efficient array indexing and assignment operations.

Two algorithmic implementations were developed to demonstrate the computational benefits of vectorization:
•	Vectorized Implementation: Utilizes NumPy array operations and SciPy's cdist function for simultaneous distance calculations across all grid cells and tiles.
•	Loop-based Implementation: Employs traditional nested Python loops for sequential tile matching, serving as a performance baseline for comparison.

Performance Metrics
Quality assessment employs two standard image similarity metrics validated in computer vision research:
-	Mean Squared Error (MSE): Measures average squared pixel differences between original and reconstructed images. Lower values indicate higher fidelity reconstruction.
-	Structural Similarity Index (SSIM): Evaluates perceptual image quality by considering luminance, contrast, and structural information. Values range from -1 to 1, with higher values indicating better visual similarity.
