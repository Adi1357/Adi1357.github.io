---
layout: home
lede: "I want robots to learn manipulation from *existing human video*, a far larger source of data than teleoperation. That video cannot be re-shot with better cameras, so the people, objects and motion in it have to be recovered in 3D from what is already there. I study *which errors in that recovered motion a policy can tolerate*, and which are worth correcting."
highlights:
  - stat: "#1"
    label: "Ranked master's project in Information & Electrical Engineering, Cambridge"
  - stat: "6×"
    label: "Lower human reconstruction error from fine-tuning a 3D foundation model"
  - stat: "Distinction"
    label: "MEng in Information & Computer Engineering, University of Cambridge"
open_to:
  badge: "PhD applicant, open to roles"
  title: "Applying for PhDs; open to robotics and research roles"
  text: "I am applying to PhD programs for Fall 2027 in robotics and computer vision. I am also looking for robotics and research roles, and ML engineering roles at AI startups. I would love to hear from anyone working on robot learning from human video, 3D perception, manipulation, world models, or AI agents."
  topics:
    - Robot learning
    - Learning from human video
    - Computer vision & 3D
    - Manipulation
    - World models
    - AI agents
research_lede: "My aim is to enable robots to learn manipulation from existing human video, a far larger source of data than teleoperation. Learning from it usually means recovering hands, objects and cameras in 3D, and those estimates are imperfect. Rather than chase a perfect reconstruction, I want to find which parts a policy actually needs, how uncertain they are, and which flaws are worth correcting: scale and camera motion first, then temporal and contact effects. The point is to turn video that already exists into training data at scale."
news:
  - date: "Nov 2026"
    text: "Studied which 3D errors matter for robot learning on 100 <a href=\"https://droid-dataset.github.io/\">DROID</a> clips: crude depth at the right scale beat detailed depth at the wrong one."
  - date: "Oct 2026"
    text: "Built a real-time surgical tool-tip detector in a one-day XRLabs Vision Challenge."
  - date: "Sep 2026"
    text: 'Joined <a href="https://seal.run">Seal</a> (YC S20) as a Founding Engineer, building Neil, an autonomous AI agent for pharmaceutical scientists.'
  - date: "Jun 2026"
    text: "Graduated from Cambridge with an MEng with Distinction. My master's project ranked #1 in Information and Electrical Engineering and won the UK national IET Prize."
  - date: "Oct 2025"
    text: "Started my master's thesis on 3D human telepresence, supervised by Dr. Matthew A. Johnson (Microsoft)."
  - date: "Jun 2025"
    text: "Summer Analyst in Industrials M&A at Lazard, London."
  - date: "Jun 2024"
    text: "Technical Consulting Software Intern at Eseye, building IoT network monitoring on AWS."
  - date: "Jul 2023"
    text: "Engineering Intern at Marshall Futureworx, Cambridge."
  - date: "Oct 2022"
    text: 'Started at <a href="https://www.trin.cam.ac.uk/">Trinity College, Cambridge</a> and joined Cambridge University Eco Racing.'
---

I completed my MEng in Information and Computer Engineering at the [University of Cambridge](https://www.cam.ac.uk/) (Trinity College) with Distinction. For my master's thesis, supervised by Dr. Matthew A. Johnson (Microsoft), I reconstructed people in 3D from three ordinary webcams, fine-tuning the VGGT foundation model for sparse-view human reconstruction. It taught me two things I now build on: anchor on the geometry you already know and learn only the correction, and judge a reconstruction by the decisions it supports rather than by how it looks.

Currently I am a Founding Engineer at [Seal](https://seal.run) (YC S20), where I build Neil, an autonomous AI agent for pharmaceutical scientists: its sandboxed code execution, persistent memory, independent verifier, and evaluation framework.
