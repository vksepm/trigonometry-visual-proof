# Interactive Trigonometric Identity Visualizer

An interactive, web-based educational tool that provides a step-by-step visual proof of the angle sum formula for sine: **sin(A + B) = sin(A)cos(B) + cos(A)sin(B)**.

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=flat&logo=javascript&logoColor=%23F7DF1E)
![p5.js](https://img.shields.io/badge/p5.js-ED225D?style=flat&logo=p5.js&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=flat&logo=tailwind-css&logoColor=white)

## 📚 What This Project Does

This tool transforms the abstract geometric proof of the sine angle sum formula into an intuitive, interactive learning experience. Instead of struggling with static textbook diagrams, students can:

- Navigate through 16 carefully sequenced proof steps
- See geometric constructions build up progressively
- Understand *why* the formula works, not just memorize it
- Review previous steps at their own pace

## ✨ Why This is Useful

### The Problem
The geometric proof for sin(A + B) is notoriously difficult to follow in traditional textbooks. Students often get lost in the complexity of multiple triangles, helper lines, and angle relationships.

### The Solution
This visualizer breaks down the proof into discrete, manageable steps with:
- **Color-coded lines** to distinguish goal segments from helper constructions
- **Highlighted triangles** to focus attention on relevant sub-proofs
- **Synchronized explanations** that clearly state what's being shown
- **Visual angle markers** showing different occurrences of the same angle
- **A unit circle backdrop** providing context for the construction

## 🚀 Getting Started

### Prerequisites
All you need is a modern web browser (Chrome, Firefox, Safari, or Edge).

### Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/interactive-sina+b-proof.git
   cd interactive-sina+b-proof
   ```

2. **Open the file:**
   Simply open `angle_sum_proof.html` in your web browser:
   ```bash
   # On Windows
   start angle_sum_proof.html
   
   # On macOS
   open angle_sum_proof.html
   
   # On Linux
   xdg-open angle_sum_proof.html
   ```

3. **Navigate through the proof:**
   - Click **Next** to advance to the next step
   - Click **Previous** to review earlier steps
   - Read the explanation on the left while observing the visual on the right

### Quick Demo

The proof walks through these key stages:

1. **Setup** (Steps 1-2): Establish the unit circle and identify that sin(A + B) = PQ
2. **Construction** (Steps 3-5): Add helper lines to create analyzable triangles
3. **First Component** (Steps 6-9): Prove that RS = sin(A)cos(B)
4. **Second Component** (Steps 10-14): Prove that PT = cos(A)sin(B)
5. **Conclusion** (Steps 15-16): Combine the components to get the final formula

## 🎓 Target Audience

- **Students**: Middle school (Algebra 2) through high school (Pre-Calculus/Trigonometry)
- **Educators**: Teachers seeking an interactive classroom demonstration tool
- **Self-learners**: Anyone studying trigonometry who needs clearer explanations

## 🏗️ Technical Architecture

### Technology Stack

- **HTML5**: Single-file application structure
- **Tailwind CSS**: Responsive, modern styling via CDN
- **p5.js**: Canvas-based geometric visualization
- **Vanilla JavaScript**: State management and navigation logic

### Key Components

```mermaid
graph TD
    A[HTML Structure] --> B[Navigation Controls]
    A --> C[Explanation Panel]
    A --> D[p5.js Canvas]
    B --> E[State Manager]
    C --> E
    D --> E
    E --> F[Steps Array]
    F --> G[drawStep Functions]
    G --> D
```

### Project Structure

```
interactive-sina+b-proof/
├── angle_sum_proof.html    # Main application (self-contained)
├── PRD.md                   # Product Requirements Document
├── README.md                # This file
└── .github/
    └── prompts/
        └── create-readme.prompt.md
```

## 🎨 Features

### Current Features (V1)

- ✅ 16-step progressive proof sequence
- ✅ Interactive navigation with Previous/Next buttons
- ✅ Color-coded geometric components
- ✅ Triangle highlighting for focused explanations
- ✅ Multiple angle visualizations showing equal angles
- ✅ Right-angle markers for clarity
- ✅ Dashed unit circle background
- ✅ Responsive two-column layout
- ✅ Self-contained HTML file (no build step required)

### Planned Enhancements (Future Versions)

- 🔲 **V2**: Additional identity proofs (cos(A + B), sin(A - B), cos(A - B))
- 🔲 **V2**: Interactive sliders to dynamically adjust angles A and B
- 🔲 **V3**: Navigation menu for multiple identity proofs

## 🤝 Contributing

Contributions are welcome! Here are some ways you can help:

### How to Contribute

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)
3. **Make your changes** and test thoroughly
4. **Commit your changes** (`git commit -m 'Add some amazing feature'`)
5. **Push to the branch** (`git push origin feature/amazing-feature`)
6. **Open a Pull Request**

### Contribution Ideas

- Add proofs for other trigonometric identities
- Improve mobile responsiveness
- Add accessibility features (ARIA labels, keyboard navigation)
- Create interactive angle sliders
- Add animation transitions between steps
- Translate explanations to other languages
- Write unit tests for geometric calculations

## 📖 Documentation

- [Product Requirements Document](PRD.md) - Detailed feature specifications and requirements

## 💡 Getting Help

If you encounter issues or have questions:

1. **Check existing issues** in the repository
2. **Open a new issue** with a clear description of your problem
3. **Include details**: Browser version, operating system, and steps to reproduce

## 👥 Maintainers

This project is maintained by the community. Current maintainers:

- [@vksepm](https://github.com/vksepm)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Built with [p5.js](https://p5js.org/) - Creative coding library
- Styled with [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- Inspired by the need to make geometric proofs more accessible to students

---

**Made with ❤️ for students learning trigonometry**
