# Cation-Exchange Elution Profile Predictor
**Rachel Zawacki EN.585.771.81.FA26 Biomedical Data Science Final Project**

App demonstration:
https://drive.google.com/file/d/1yyBJXBheX1NlWZnp1TWGQqIZmNuedXD5/view?usp=share_link

This cation-exchange elution profile prediction app aims to simplify antibody purification by allowing prior experimentation to inform new methods!

To use this app, you will need a csv file containing your experimental data, making sure to include construct ID, construct type, resin, and sequence. You will also need the sequence of an antibody you with to purify, in fasta format.

To use the app:
1) Upload your chosen csv file with historical purification data
2) Input a sequence of an antibody you would like to predict purification for
3) Set experimental parameters based on your initial desired conditions, and feel free to play around with combinations and how they may change your expected output
4) Take a look at the generated bio python protein properties for more informed experimental results
5) Take a look at generated Yamamoto equation constants
6) Hit "Plot Chromatogram" to generate an initial plot
7) Change constants and generate plots as desired
8) To dive deeper into model performance and experimental feature analysis, navigate to the second tab
9) Compare models and performance on Yamamoto equation constants
10) Look at and download the final data with constants and bio python properties appended
 
**References**
- *Yamamoto LGE Model:* Yamamoto, S., Nomura, M., & Sano, Y. (1987). AIChE Journal, 33(9), 1426–1434.
- *Steric Mass Action (SMA) Isotherm:* Brooks, C. A., & Cramer, S. M. (1992). AIChE Journal, 38(12), 1969–1978.
- *CADET Framework:* Leweke, S., & von Lieres, E. (2018). Computers & Chemical Engineering, 113, 274–294 ([github.com/cadet](https://github.com/cadet)).
- *Biopython:* Cock, P. J. A., et al. (2009). Bioinformatics, 25(11), 1422–1423.
- *Scikit-learn:* Pedregosa, F., et al. (2011). Journal of Machine Learning Research, 12, 2825–2830.
- Google Gemini Hydrogen - Synthetic chromatography dataset generation to avoid IP issues with actual experimental data 
    
