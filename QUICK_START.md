# Quick Start Guide - Guitar Synthesis CEP

## Overview
This quick start will get you up and running with the Digital Guitar Sound Synthesis system in minutes.

---

## Prerequisites

Install required Python packages:
```bash
pip install numpy scipy matplotlib sounddevice
```

---

## Step 1: Run the Notebook

Open `implementation.ipynb` in Jupyter or VS Code and execute cells in order:

### Cell 1: Enhanced Karplus-Strong Algorithm
- Defines the main synthesis function
- Creates white noise initialization
- Implements filtering and decay

**Run this first** ✓

### Cell 2: Generate All Open-String Guitar Notes
- Creates buffers for all 6 guitar strings
- Initializes note cache for faster access
- Prints frequency information

**Status check:** You should see frequency data printed

### Cell 3: Chord Generation and Superposition
- Implements chord synthesis via note superposition
- Tests Em and Gmaj chords

**Status check:** See chord generation confirmation

### Cell 4: Musical Composition and Sequencing
- Creates full musical piece with structure
- Implements tempo control

**Status check:** Composition duration displayed (~30-45 seconds)

### Cell 5: Export to WAV Format
- Saves composition to WAV files
- Creates individual note files for reference

**Output files created:**
- ✓ `guitar_composition.wav` (main file)
- ✓ `note_E4.wav`, `note_B3.wav`, etc.

### Cell 6: System Analysis
- Analyzes frequency accuracy
- Displays error metrics
- Validates physical model correctness

**Status check:** Frequency analysis table printed with all notes

### Cell 7: Peer Feedback Framework
- Initializes feedback collection system
- Ready for peer evaluations

**Next step:** Collect feedback using the template

### Cell 8: Visualization and Signal Analysis
- Generates 4-part analysis figure
- Time-domain, frequency, decay, and chord plots

**Output:** `analysis_visualization.png` created

### Cell 9: Implementation Summary
- Markdown documentation
- Displays in notebook as formatted text

**For reference:** Read this summary

---

## Step 2: Test the Audio

After Step 1, you should have WAV files ready to play:

```python
# Quick test
import sounddevice as sd
from scipy.io import wavfile

# Load and play the composition
fs, audio = wavfile.read(r'e:\SNS CEP\guitar_composition.wav')
sd.play(audio, fs)
sd.wait()
```

**Expected sound:** Musical piece with guitar-like tones

---

## Step 3: Collect Peer Feedback

### Option A: Automated Feedback Entry (Python)

```python
# Add feedback programmatically
feedback_collector.add_feedback(
    listener_name='Peer Name',
    tonal_quality_score=8,
    clarity_score=7,
    realism_score=7,
    comments='Comment here'
)

# Repeat for each peer (3-5 minimum)
feedback_collector.add_feedback(...)
feedback_collector.add_feedback(...)
feedback_collector.add_feedback(...)

# Display results
feedback_collector.display_results()

# Save results
feedback_collector.export_feedback(r'e:\SNS CEP\peer_feedback_results.json')
```

### Option B: Manual Form Collection

1. Print/share `PEER_FEEDBACK_TEMPLATE.md` with listeners
2. Have them complete the form
3. Manually enter scores into Python:

```python
# Enter data from completed forms
feedback_collector.add_feedback('Listener 1', 7, 8, 7, 'Comments from form')
feedback_collector.add_feedback('Listener 2', 8, 7, 8, 'Comments from form')
# ... etc
```

---

## Step 4: Create Custom Compositions

Modify the composition structure:

```python
def my_custom_composition(fs=44100, bpm=120):
    composition = []
    beat_duration = 60.0 / bpm
    
    # Add your sequence here
    # Example: Play Em chord for 4 beats
    em = generate_chord(['E4', 'G3', 'B3'], beat_duration * 4, fs=fs)
    composition.extend(em)
    
    # Convert to array and normalize
    composition = np.array(composition)
    max_val = np.max(np.abs(composition))
    if max_val > 0:
        composition = composition / max_val * 0.95
    
    return composition

# Generate and export
custom = my_custom_composition(bpm=110)
export_to_wav(custom, r'e:\SNS CEP\my_song.wav')
```

---

## Step 5: Generate Documentation Report

Compile all results:

```python
print("=" * 70)
print("DIGITAL GUITAR SYNTHESIS SYSTEM - FINAL REPORT")
print("=" * 70)

# 1. Display system specs
print("\n1. SYSTEM SPECIFICATIONS")
print(f"   Sampling Rate: 44.1 kHz")
print(f"   Guitar Notes: 6 (E2, A2, D3, G3, B3, E4)")
print(f"   Audio Format: 16-bit PCM WAV")

# 2. Show analysis results
print("\n2. FREQUENCY ANALYSIS")
print("   See console output from Cell 6")

# 3. Display peer feedback
print("\n3. PEER FEEDBACK SUMMARY")
feedback_collector.display_results()

print("\n" + "=" * 70)
```

---

## Troubleshooting

### Issue: "No module named 'sounddevice'"
**Solution:** 
```bash
pip install sounddevice
```

### Issue: "No module named 'scipy'"
**Solution:** 
```bash
pip install scipy matplotlib
```

### Issue: WAV files not created
**Solution:** 
- Check directory path: `e:\SNS CEP\`
- Ensure directory exists
- Check file permissions
- Verify sp.io.wavfile is available: `from scipy.io import wavfile`

### Issue: No sound output when running audio
**Solution:**
- Check default audio device: `sd.default.device`
- Test with simple sine wave first:
  ```python
  import sounddevice as sd
  import numpy as np
  fs = 44100
  duration = 1
  freq = 440
  t = np.linspace(0, duration, int(fs*duration))
  y = np.sin(2*np.pi*freq*t)
  sd.play(y, fs)
  sd.wait()
  ```

### Issue: Audio sounds distorted/clipped
**Solution:**
- Output is pre-normalized to 0.95 amplitude
- If still clipping, reduce output volume in playback app
- Check for extreme feedback within generate functions

---

## Project Deliverables Checklist

- [ ] `guitar_composition.wav` created (main output)
- [ ] `note_*.wav` files created (6 individual notes)
- [ ] `analysis_visualization.png` generated
- [ ] System analysis printed to console
- [ ] 3-5 peer feedback entries collected
- [ ] Peer summary statistics displayed
- [ ] `peer_feedback_results.json` saved
- [ ] `PROJECT_DOCUMENTATION.md` complete
- [ ] `PEER_FEEDBACK_TEMPLATE.md` used for collection
- [ ] Notebook fully executed without errors

---

## Running Time

Expected execution times:
- Cell 1 (Algorithm definition): < 1 second
- Cell 2 (Generate notes): ~10 seconds
- Cell 3 (Chord testing): ~5 seconds
- Cell 4 (Composition): ~15 seconds
- Cell 5 (Export WAV): ~5 seconds
- Cell 6 (Analysis): ~30 seconds
- Cell 7 (Setup feedback): < 1 second
- Cell 8 (Visualization): ~10 seconds
- Cell 9 (Documentation): < 1 second

**Total execution time: ~2 minutes**

---

## Key System Parameters

You can adjust these for different results:

```python
# Decay factor (lower = faster decay, higher = longer sustain)
decay = 0.996  # Try 0.990 to 0.999

# Tempo
bpm = 100  # Try 80-140

# Duration of notes/chords
duration = 1.5  # Seconds

# Note frequency (already set for guitar tuning)
guitar_notes = {
    "E4": 329.63,
    "B3": 246.94,
    "G3": 196.00,
    "D3": 146.83,
    "A2": 110.00,
    "E2": 82.41,
}
```

---

## Next Steps After Completion

1. **Peer Presentation:** Play composition for class, collect feedback
2. **Analysis:** Discuss how system models real guitar physics
3. **Extension Ideas:** 
   - Add MIDI interface
   - Implement FX (reverb, distortion)
   - Real-time parameter control
   - Additional instruments

---

**Need Help?** Check `PROJECT_DOCUMENTATION.md` for detailed explanations.

