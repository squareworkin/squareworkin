from PIL import Image, ImageDraw, ImageFont
from pathlib import Path

# Create a transparent, GitHub-README-friendly segmented stack graphic.
W, H = 1400, 118
img = Image.new("RGBA", (W, H), (0, 0, 0, 0))
d = ImageDraw.Draw(img)

font_candidates = [
    "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf",
    "/usr/share/fonts/truetype/liberation2/LiberationSans-Regular.ttf",
]
font_bold_candidates = [
    "/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf",
    "/usr/share/fonts/truetype/liberation2/LiberationSans-Bold.ttf",
]
font_path = next((p for p in font_candidates if Path(p).exists()), None)
bold_path = next((p for p in font_bold_candidates if Path(p).exists()), font_path)
font = ImageFont.truetype(font_path, 23) if font_path else ImageFont.load_default()
small = ImageFont.truetype(font_path, 20) if font_path else ImageFont.load_default()

# Segmented pink-to-muted-rose bar, similar to the supplied reference.
colors = ["#f7c4d2", "#e9a9bc", "#d18fa5", "#b77c91", "#8b6878", "#51434b"]
x0, y0, bar_w, bar_h, gap = 8, 8, 1384, 13, 6
segment_w = (bar_w - gap * (len(colors)-1)) / len(colors)
for i, color in enumerate(colors):
    x = x0 + i * (segment_w + gap)
    d.rounded_rectangle((x, y0, x + segment_w, y0 + bar_h), radius=5, fill=color)

labels = ["C++", "Python", "JavaScript", "React", "Node.js", "FastAPI", "MySQL", "MongoDB", "AWS", "Docker"]
# distribute labels in a single line, each with a pink square marker
x = 8
y = 53
for label in labels:
    d.rounded_rectangle((x, y + 7, x + 11, y + 18), radius=2, fill="#f2a9bf")
    x += 21
    d.text((x, y), label, font=small, fill="#eadde2")
    bbox = d.textbbox((x, y), label, font=small)
    x += (bbox[2] - bbox[0]) + 25

stack_path = Path("/mnt/data/tech-stack.png")
img.save(stack_path)

readme = r'''<div align="center">
  <img src="leopard-banner.png" alt="Twinkle Sati — Developer, ML Enthusiast and Cloud Learner" width="100%">
</div>

<br>

## ✨ About Me

I'm a Computer Science undergraduate who enjoys solving problems, building scalable applications, and exploring **AI/ML and cloud technologies**. I love turning ideas into practical solutions and continuously learning new tools.

<br>

## 🎀 Tech Stack

<img src="tech-stack.png" alt="Tech stack: C++, Python, JavaScript, React, Node.js, FastAPI, MySQL, MongoDB, AWS and Docker" width="100%">

<br>

## ✧ Core Skills & Highlights

<p>
  <img src="https://img.shields.io/badge/Data_Structures_%26_Algorithms-292027?style=flat-square&labelColor=292027&color=f0b0c2" alt="Data Structures and Algorithms">
  <img src="https://img.shields.io/badge/400%2B_DSA_Problems_(GFG_%2B_LeetCode)-292027?style=flat-square&labelColor=292027&color=f0b0c2" alt="400 plus DSA problems">
  <img src="https://img.shields.io/badge/Problem_Solving-292027?style=flat-square&labelColor=292027&color=f0b0c2" alt="Problem solving">
  <img src="https://img.shields.io/badge/Full--Stack_Development-292027?style=flat-square&labelColor=292027&color=f0b0c2" alt="Full-stack development">
  <img src="https://img.shields.io/badge/AI_/_ML-292027?style=flat-square&labelColor=292027&color=f0b0c2" alt="AI and ML">
  <img src="https://img.shields.io/badge/Cloud_Computing-292027?style=flat-square&labelColor=292027&color=f0b0c2" alt="Cloud computing">
  <img src="https://img.shields.io/badge/2_AWS_Certifications-292027?style=flat-square&labelColor=292027&color=f0b0c2" alt="Two AWS certifications">
  <img src="https://img.shields.io/badge/API_Development-292027?style=flat-square&labelColor=292027&color=f0b0c2" alt="API development">
  <img src="https://img.shields.io/badge/Generative_AI_/_RAG-292027?style=flat-square&labelColor=292027&color=f0b0c2" alt="Generative AI and RAG">
</p>

**AWS Certifications**
- AWS Certified Cloud Practitioner
- AWS Certified Solutions Architect – Associate

<p align="center">
  <a href="https://www.linkedin.com/in/YOUR-LINKEDIN-USERNAME/">LinkedIn</a>
</p>
'''
Path("/mnt/data/README.md").write_text(readme, encoding="utf-8")
print("Created corrected README.md and tech-stack.png.")
