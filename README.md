# Enhancing Speech Recognition with Emotion in Brain–Computer Interfaces

This project is a Bachelor Semester Project (S6) at the University of Luxembourg. It investigates how emotion‑sensitive EEG features can improve the recognition of covert (imagined) speech for non‑invasive Brain–Computer Interfaces (BCIs).

## 1. Motivation and Problem

Imagined (covert) speech BCIs aim to decode internal verbal commands directly from EEG, offering a communication channel for people with severe speech or motor impairments. However:

- EEG is noisy, low‑amplitude, and highly variable across trials and subjects.
- Emotional state, attention, and fatigue further change the EEG patterns, degrading classifier robustness.

The project hypothesis is that explicitly modeling emotion‑related EEG structure (via entropy and divergence measures) can make covert speech classes more separable, and thus improve downstream classification.

## 2. Dataset and Task

- Modality: EEG, 64 channels, sampling at 250 Hz.
- Paradigm: overt and covert speech tasks.
- Covert commands (focus of the project):
  - UP (C21)
  - LEFT (C22)
  - RIGHT (C23)
  - PICK (C24)
  - PUSH (C25)
- Goal: Analyze how these five imagined commands differ in their spectral and information‑theoretic EEG signatures, with a focus on emotion‑sensitive patterns.

## 3. Processing Pipeline

### 3.1 Data Loading and Preprocessing

1. Load raw multi‑participant EEG recordings in FIF format.
2. Apply basic cleaning:
   - Notch filter to remove line noise.
   - Band‑pass filter between 1–45 Hz.
3. Artifact removal via Independent Component Analysis (ICA):
   - Identify components correlated with eye channels (Fp1, Fp2, Fz) and motion channels (x_dir, y_dir, z_dir).
   - Exclude those components and reconstruct cleaned EEG.
4. Keep only EEG channels for further analysis.

### 3.2 Event Segmentation

1. Use event markers to identify task periods.
2. Map events to class labels:
   - 21–25 for the five covert commands.
3. For each event:
   - Extract a fixed‑length epoch (1000 samples).
   - Pad or truncate trials as necessary.
4. Build separate datasets for covert trials with corresponding labels.

### 3.3 Class‑wise Averaging

To reduce inter‑trial noise and highlight stable neural patterns:

- Group all valid trials per covert class.
- Compute the mean EEG signal over trials per channel and time sample.
- Store one average epoch per class, preserving the original shape (channels × time).

These class‑average signals become the basis for later spectral and information‑theoretic analyses.

## 4. Spectral Decomposition and Normalization

### 4.1 Frequency Bands

Each class‑average EEG is decomposed into canonical bands:

- Delta: 1–4 Hz  
- Theta: 5–8 Hz  
- Alpha: 8–12 Hz  
- Beta: 13–30 Hz  

A FIR bandpass filter is applied per band, channel, and class to isolate frequency‑specific activity.

### 4.2 Z‑Score Normalization

For each band and class:

- Normalize each channel to zero mean and unit variance.
- This reduces amplitude differences and improves comparability across channels and classes.

The output is a set of band‑specific, normalized EEG matrices for all five commands.

## 5. Emotion‑Sensitive Feature Extraction

### 5.1 Sample Entropy

- Sample entropy quantifies signal complexity.
- Computed per channel and class using:
  - Embedding dimension \(m = 2\)
  - Tolerance \(r = 0.2 \times\) signal standard deviation
- Findings:
  - RIGHT and PUSH have the highest mean entropies, indicating more complex or variable neural dynamics.
  - This is interpreted as higher cognitive or emotional engagement for these commands.

### 5.2 Cross‑Entropy Between Classes

- Reference class: UP.
- Convert average EEG signals into probability distributions (e.g., via softmax across time).
- Compute cross‑entropy between UP and each other class.

Observed pattern:

- LEFT: high cross‑entropy vs UP  
- RIGHT: higher  
- PICK and PUSH: highest

This indicates that PICK and PUSH are the most distinct from UP in the probability‑space representation, consistent with distinct mental imagery and emotional/cognitive content.

### 5.3 KL Divergence per Channel

A histogram‑based approximation is used to estimate Kullback–Leibler (KL) divergence:

1. For two class‑average signals \(A\) and \(B\) with shape (channels × time):
   - For each channel, compute normalized histograms of amplitude values.
   - Use shared bin edges for \(A\) and \(B\).
2. Replace zeros with a small epsilon to avoid log‑singularities.
3. Compute \(D_{\mathrm{KL}}(P \Vert Q)\) between the two histograms.
4. Repeat for all channel pairs and class pairs, per frequency band.

This yields 64‑dimensional KL vectors describing channel‑wise dissimilarity between commands.

## 6. Results by Frequency Band

### 6.1 Theta Band (5–8 Hz)

- Strong divergence between:
  - UP vs LEFT
  - UP vs RIGHT
- Many channels with KL > 0.5, especially in frontal and centro‑parietal regions.
- Interpretation:
  - Theta is strongly involved in cognitive control, working memory, and emotional processing.
  - Directional imagined commands recruit distinct frontal networks, and these differences are captured by KL divergence.

### 6.2 Delta Band (1–4 Hz)

- Largest KL values overall (means often > 0.6, maxima > 8–10 in some comparisons).
- Particularly strong separation for:
  - LEFT vs RIGHT (pronounced asymmetry, especially in right fronto‑central electrodes).
- Interpretation:
  - Delta oscillations are linked to attention, salience, and slow affective processes.
  - Strong Delta divergence suggests that combining speech and emotion features is beneficial for distinguishing imagined directions.

### 6.3 Alpha Band (8–12 Hz)

- Moderate but useful divergences:
  - UP vs PICK
  - UP vs RIGHT
- Strongest contributions from midline and parietal channels.
- Some class pairs (e.g., PICK vs PUSH) show low KL, suggesting similar attentional/inhibitory states.
- Interpretation:
  - Alpha relates to attention and inhibition.
  - Differences in Alpha power reflect how each imagined command engages attentional and motor‑inhibition mechanisms.

### 6.4 Beta Band (13–30 Hz)

- Most discriminative for:
  - UP, RIGHT, PUSH
- High divergence in motor‑related channels (around central/motor cortex).
- PICK is less distinct in Beta, indicating overlapping motor imagery or control patterns with other commands.
- Interpretation:
  - Beta is central to motor planning and inner speech.
  - Beta‑based features are particularly valuable for commands with strong motor imagery components.

## 7. Topographic Visualization

KL divergence vectors are projected to 2D scalp topographies:

- Standard 10–20 montage with 64 channels.
- Plot per class pair and band (e.g., UP vs LEFT in Theta, LEFT vs RIGHT in Delta).
- Strong divergences cluster in frontal, central, and parietal regions, indicating localized neural sources of class separability.

These maps:

- Help identify the most informative electrodes.
- Provide intuitive evidence of spatially distinct neural patterns for different imagined commands.

## 8. Main Conclusions

- Emotion‑modulated EEG structure (captured by entropy, cross‑entropy, and KL divergence) significantly improves the discriminability of covert speech commands.
- Delta and Theta bands carry the most robust class‑separating information for directional commands and LEFT vs RIGHT.
- Alpha and Beta bands add important complementary information about attention, inhibition, and motor planning.
- A multi‑band, information‑theoretic approach supports:
  - Better feature selection (frequency bands and channels).
  - Emotion‑aware, robust covert speech decoding.

## 9. Implications and Future Work

This work suggests several directions for future BCIs:

- **Emotion‑aware BCIs**: Incorporate emotion‑sensitive features to adapt decoding to the user’s affective state.
- **Feature engineering & ML**:
  - Feed band‑specific entropy and KL features into machine learning or deep learning models for classification.
  - Combine spatial filtering (e.g., CSP) with the frequency‑band analysis to optimize channel subsets.
- **Emotion‑rich datasets**:
  - Move beyond neutral directional commands and use emotionally valenced words or sentences.
  - Quantify how explicit emotional content changes EEG separability.
- **Toward real‑time systems**:
  - Optimize the pipeline for online processing.
  - Explore subject‑specific calibration and adaptation.

---