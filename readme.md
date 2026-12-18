# BioVerse — Interactive Biology Explorer

**Live Demo:** [https://bioverse-jet.vercel.app/](https://bioverse-jet.vercel.app/)

**BioVerse** is a self-contained, browser-based educational web application designed for both **High School (Grades 9–12)** and **Undergraduate (B.Sc. / University)** biology learners. On launch, students choose their preferred academic track and navigate through 6 core biology domains—36 subtopics in total—brought to life with custom domain illustrations, pictorial concept cards, interactive visual labs, animated step-by-step flowcharts, brainstorming boards, quick concept checks, and curated further-study resources.

## Key Features

* **Dual-Track Learning Paths**: Dedicated **High School Level** and **Undergraduate Level** sections with tailored explanations, analogies, quantitative models, and instant track switching from the top navigation bar.

* **Complete 36-Subtopic Curriculum**: 6 biology modules per track, each broken into 3 navigable subtopics with sidebar navigation, mobile drawer support, and Previous/Next lesson controls.

* **Live Concept Search**: Filter modules and subtopics in real time by keyword (such as *Punnett*, *Krebs*, *CRISPR*, *Lotka-Volterra*, *Rubisco*, or *lac operon*).

* **Pictorial Concept Cards & Custom Illustrations**: Every module features an embedded domain illustration and scannable visual cards covering every syllabus topic.

* **12 Interactive Visual Labs & Animations**: Hands-on SVG and HTML5 Canvas simulators where students adjust sliders and toggles to observe biological systems in action.

* **Interactive Process Flowcharts**: Every subtopic includes a clickable 4-stage pathway diagram with an **Animate Pathway** button that steps through each stage automatically.

* **Brainstorming Studio & Quick Concept Check**: Each lesson ends with open-ended thought-experiment prompts (with optional thinking clues), a 2-question instant-feedback concept check, and a personal **Brainstorm Board** where students can pin, tag (*Hypothesis*, *Question*, *Real-World Link*), delete, and copy their notes.

* **Curated Further-Study Resources**: Level-appropriate external study links for every domain, including Khan Academy, Learn.Genetics, HHMI BioInteractive, OpenStax Biology 2e, Nature Scitable, MIT OpenCourseWare, and NCBI Bookshelf.

* **Local Progress Persistence**: Completed subtopics, quiz answers, and pinned brainstorm notes are automatically saved in the browser via `localStorage`, with a one-click reset option in the footer.

## Curriculum Coverage

### High School Level (6 Modules • 18 Subtopics)

| Module | Subtopics Covered |
| ----- | ----- |
| **1. Genetics & Evolution** | Heredity • Genetic Diversity • Evolution |
| **2. Cellular & Molecular Biology** | Cell Structure & Transport • Metabolism • Molecular Processes |
| **3. Ecology & Conservation** | Ecosystems & Energy • Populations & Communities • Biodiversity & Sustainability |
| **4. Human Biology** | Anatomy & Physiology • Neuroscience • Immunology |
| **5. Microbiology** | Types of Microbes • Roles in Nature • Health & Everyday Uses |
| **6. Botany** | Plant Structure & Diversity • Photosynthesis & Growth • Reproduction & Agriculture |

### Undergraduate Level (6 Modules • 18 Subtopics)

| Module | Subtopics Covered |
| ----- | ----- |
| **1. Genetics & Evolution** | Transmission & Molecular Genetics • Population & Quantitative Genetics • Evolutionary Biology & Genomics |
| **2. Cellular & Molecular Biology** | Cell Architecture & Signaling • Biochemistry & Bioenergetics • Gene Expression, Cell Cycle & Lab Methods |
| **3. Ecology & Conservation** | Population & Community Dynamics • Ecosystem & Landscape Ecology • Conservation Science & Sustainability |
| **4. Human Biology** | Systems Physiology & Integration • Neuroscience • Immunology |
| **5. Microbiology** | Microbial Diversity & Physiology • Microbial Genetics & Ecology • Medical & Industrial Microbiology |
| **6. Botany** | Plant Anatomy, Systematics & Evolution • Plant Physiology & Biochemistry • Plant Ecology & Sustainable Agriculture |

## Interactive Visual Labs Included

| Track | Domain | Simulator / Animation |
| ----- | ----- | ----- |
| **High School** | Genetics & Evolution | **Punnett Square Simulator** (Complete, Incomplete, and Codominance modes) |
| **High School** | Cellular & Molecular Biology | **Live Cell Membrane Transport Animation** (Diffusion, Osmosis, and ATP Active Transport on HTML5 Canvas) |
| **High School** | Ecology & Conservation | **10% Energy Pyramid Visualizer** (Interactive producer-to-apex trophic energy calculator) |
| **High School** | Human Biology | **Interactive Reflex Arc & Nerve Impulse** (Animated SVG stimulus-to-muscle impulse pathway) |
| **High School** | Microbiology | **Bacterial Binary Fission Simulator** (Generation counter and exponential $2^n$ visual growth) |
| **High School** | Botany | **Photosynthesis & Chloroplast Output Lab** (Sunlight/water sliders and animated $O_2$ bubble output) |
| **Undergraduate** | Genetics & Evolution | **Population Genetics Trajectory Simulator** (Hardy-Weinberg baseline and recessive selection curve) |
| **Undergraduate** | Cellular & Molecular Biology | **Michaelis-Menten Kinetics Lab** ($V_{max}$, $K_m$, Competitive & Non-Competitive inhibition curves) |
| **Undergraduate** | Ecology & Conservation | **Lotka-Volterra Predator–Prey Oscillator** (Live coupled prey/predator cycle graph) |
| **Undergraduate** | Human Biology | **All-or-None Action Potential Trace** (Threshold stimulus control, $Na^+$ influx, and $K^+$ efflux) |
| **Undergraduate** | Microbiology | **Interactive *E. coli lac* Operon Switch** (Lactose and glucose toggles controlling LacI & CAP-cAMP) |
| **Undergraduate** | Botany | **C3 vs. C4 vs. CAM Carbon Fixation Comparator** (Temperature and drought efficiency comparison) |

## Tech Stack

* **Core**: Self-contained single-file HTML5, CSS3, and Vanilla JavaScript (`index.html`) — zero build step required.

* **Styling & Typography**: Tailwind CSS (`3.4.17` via CDN) and Google Fonts (`Inter`).

* **Icons & Visuals**: Lucide Icons (`0.460.0` via CDN), inline SVG/Canvas animations, and embedded base64 JPEG domain illustrations.

* **Storage**: Browser `localStorage` (`bioverse_edu_state_v1`) wrapped in safe `try/catch` blocks.

* **Deployment**: Hosted on Vercel at [https://bioverse-jet.vercel.app/](https://bioverse-jet.vercel.app/).

## Getting Started

You can use BioVerse right away online at **[https://bioverse-jet.vercel.app/](https://bioverse-jet.vercel.app/)**, or run it locally with zero setup:

1. Clone or download the repository containing `index.html`.

2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, or Safari).

3. *(Optional)* Serve it locally via a lightweight static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/` in your browser.

> **Note**: Internet access is used only to load Tailwind CSS, Lucide Icons, the Inter font, and external further-study links. All curriculum data, interactive labs, flowcharts, and domain illustrations are embedded directly inside `index.html`.

## Customizing or Extending the Curriculum

All lessons live in the `CURRICULUM` object inside the `<script>` tag of `index.html`:

* **Add or edit a subtopic**: Update the `subtopics` array under any module in `CURRICULUM.hs` or `CURRICULUM.ug` with `title`, `tagline`, `summary`, `concepts`, `flowchart`, `simType`, and `brainstorm` fields.

* **Add new study links**: Edit the `RESOURCES_BY_TRACK` object mapped by track (`hs` / `ug`) and domain key (`genetics`, `cellular`, `ecology`, `human`, `microbiology`, `botany`).

* **Reset saved learner data**: Click **Reset Progress** in the app footer to clear completed subtopics, quiz selections, and brainstorm board notes.