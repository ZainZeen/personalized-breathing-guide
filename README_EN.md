# 🧘 Personalized Breathing Guide

> **Core Concept**: Customize your deep breathing rhythm

[![中文](https://img.shields.io/badge/语言-中文-red.svg)](README.md)
[![English](https://img.shields.io/badge/Language-English-blue.svg)](README_EN.md)
[![日本語](https://img.shields.io/badge/言語-日本語-green.svg)](README_JP.md)
[![한국어](https://img.shields.io/badge/언어-한국어-yellow.svg)](README_KR.md)
[![Français](https://img.shields.io/badge/Langue-Français-purple.svg)](README_FR.md)

## 🌟 Project Background

Most breathing guide applications on the market use fixed time parameters (such as uniform 4-second inhalation, 6-second exhalation). This "one-size-fits-all" approach ignores the huge differences in individual lung capacity, breathing depth, and comfort levels among users.

**Personalized Breathing Guide** was born to solve this pain point. It provides a scientific breathing time testing process that allows users to calculate personalized **"deep inhalation" and "long exhalation"** times based on their physiological limits, and apply them to classic breathing methods, thereby achieving more scientific and effective relaxation and focus experiences.

## ✨ Project Highlights

### 🎯 Core Innovation
- **Unique Personalized Breathing Time Test**: Through two rounds of guided testing, precisely measure the actual time users spend in "single deep inhalation," "double inhalation," and "long exhalation" phases, generating breathing parameters exclusive to you

### 🚀 Main Features
- **Multi-mode Breathing Guidance**: Built-in four scientifically validated classic breathing modes
- **Parameter Customization & Data Management**: Support manual editing and import/export of test data
- **Friendly and Beautiful Interface**: Simple, soft interface built with Tailwind CSS

### 🧘‍♀️ Breathing Modes
1. **Physiological Sigh** - Quick relief from stress and anxiety
2. **Box Breathing** - Quick calm and improved focus
3. **4-7-8 Breathing** - Deep relaxation and sleep aid
4. **Resonance Breathing** - Emotional stability, improved heart rate variability (HRV)

## 🛠️ Module Details

### 1. Breathing Time Test (breath-test.html)
This is the core innovation of the application, designed to replace universal parameters and obtain your exclusive breathing rhythm.

| Test Round | Objective | Test Process | Result Application |
|------------|-----------|--------------|-------------------|
| **Round 1** | Measure single deep breathing time | Nose deep inhalation (try to fill lungs) + mouth natural exhalation (don't need to completely empty), repeat 4 times | Obtain basic average inhalation and exhalation times |
| **Round 2** | Measure double deep inhalation time | Double inhalation (first deep breath, then supplementary breath to fill lungs) + long exhalation, repeat 4 times | Obtain double inhalation times for physiological sigh and matching long exhalation time |

> 💡 **After testing**, the system will calculate averages and apply these personalized parameters to the relevant modes in the breathing guide page.

### 2. Breathing Guide Homepage (index.html)
The homepage provides a visual guidance circle and timer, allowing users to choose different breathing modes for practice.

| Breathing Mode | Default Rhythm (Example) | Personalized Application |
|----------------|-------------------------|-------------------------|
| **Physiological Sigh** (sigh) | Inhale 0.8s → Inhale again 0.8s → Exhale 3.5s | Replace default inhalation/exhalation times with your personalized times from Round 2 testing |
| **Box Breathing** (box) | Inhale 4s → Hold 4s → Exhale 4s → Hold 4s | Rhythm unchanged, but users can replace inhalation/exhalation phases with custom or tested parameters through settings |
| **Resonance Breathing** (resonance) | Inhale 5.5s → Exhale 5.5s | Rhythm unchanged, but users can replace inhalation/exhalation phases with custom or tested parameters through settings |

> ✨ **Personalization Notice**: When modes apply your personalized data, the page will display **"Personalized adjustment based on your test data"** notification.

## ⚙️ Tech Stack

This is a pure frontend application that requires no backend services and is easy to deploy and run.

- **Core Languages**: HTML5, JavaScript
- **Styling Framework**: Tailwind CSS (via CDN)
- **Icon Library**: Font Awesome (via CDN)

## 🚀 How to Run

This project can run directly in a browser without complex installation configuration.

### 📥 Installation Steps
1. Download or clone the entire project files
2. Find `index.html` and `breath-test.html` files in your local file system
3. Open `index.html` file with any modern browser (Chrome, Edge, Safari, Firefox)

### 🧘‍♀️ Practice Steps

1. **Start Testing**
   - Open `index.html`
   - Click navigation links or buttons to enter the **Breathing Time Test** page (`breath-test.html`)

2. **Complete Testing**
   - Click "Start Test" button
   - Follow popup guidance to complete Round 1 and Round 2 breathing time measurements
   - After testing, export data or record averages

3. **Apply Personalized Parameters**
   - Return to homepage (`index.html`), click the "Settings" button in the top right
   - Import test results or manually enter them into the **Personalized Breathing Settings** modal
   - Select your desired breathing mode and apply personalized parameters

4. **Start Practice**
   - Choose breathing mode, click "Start" button
   - Follow visual guidance to practice with your exclusive breathing rhythm

---

**Find inner peace through scientific methods** 🌸

