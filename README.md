# Infinite Canvas

A simple, web-based infinite whiteboard application designed for notes, diagrams, and brainstorming. This project allows users to draw freely, create and manipulate nodes (text, images, embeds), connect them, pan and zoom across an unlimited canvas, and save/load their work.

![Infinite Canvas Screenshot](images/app-screenshot.png)

## Features

*   **Infinite Canvas:** Pan and zoom across an unbounded drawing space.
*   **Freehand Drawing:** Use a pen tool with customizable colors and sizes.
*   **Eraser Tool:** Easily remove unwanted drawings with adjustable brush sizes.
*   **Node Management:**
    *   Create text nodes (editable via double-click).
    *   Add image, video, or embed nodes by dragging and dropping files or URLs.
    *   Resize nodes with aspect ratio preservation for images.
*   **Connectors:** Draw lines between nodes with directional arrows.
*   **Selection & Manipulation:** Select, drag, and resize nodes. Multi-select nodes using Shift+click or marquee selection.
*   **History:** Undo and redo actions to refine your work.
*   **Persistence:** Save your entire canvas state to a JSON file and load it back.
*   **Export:** Export your current view of the canvas as a PNG image.
*   **Keyboard Shortcuts:** Quick access to common tools and actions (e.g., Ctrl+P for Pen, Spacebar to Pan, Ctrl+S to Save).
*   **Grid Overlay:** Toggle a visual grid for alignment.

## Technologies Used

*   HTML5
*   CSS3
*   Vanilla JavaScript

## Getting Started

To run this project locally:

1.  Clone the repository: `git clone https://github.com/your-username/infinite-canvas.git`
2.  Navigate into the project directory: `cd infinite-canvas`
3.  Open the `index.html` file in your web browser.

No build tools or complex setup are required for this version.

## Usage

*   **Tools:** Use the sidebar buttons to select your active tool (Select, Pan, Text, Pen, Eraser).
*   **Pan:** Hold down the `Spacebar` and drag the canvas, or click and drag on the background.
*   **Zoom:** Use your mouse wheel to zoom in and out.
*   **Nodes:**
    *   **Create Text:** Double-click anywhere to add a text node, or use `Ctrl+N`. Double-click again to edit.
    *   **Add Image/Video/Embed:** Drag and drop image files, video files, or URLs directly onto the canvas.
    *   **Resize:** Select a node and drag its corner handles. Images will maintain their aspect ratio.
    *   **Connect:** Hover over a node's edges to reveal connector handles. Click and drag from a handle to connect to another node.
*   **Pen/Eraser:** Select the Pen or Eraser tool. Use the options that appear in the toolbar to choose your color and brush size.
*   **Save/Load:** Use the floppy disk (💾) and folder (📂) icons in the sidebar, or `Ctrl+S` to save and `Ctrl+O` to load.
*   **Undo/Redo:** Use the `⤺` and `⤻` buttons in the toolbar.
*   **Export:** Click the "Export PNG" button in the toolbar.

## Contributing

Contributions are welcome! If you'd like to contribute, please follow these steps:

1.  Fork the repository.
2.  Create a new branch for your feature or bugfix (`git checkout -b feature/your-feature-name`).
3.  Make your changes and commit them (`git commit -m 'Add some feature'`).
4.  Push to the branch (`git push origin feature/your-feature-name`).
5.  Open a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.```

---

### Steps to Implement These Files Locally:

1.  **Create `.gitignore`:**
    *   Open your `infinite-canvas` folder.
    *   Create a new plain text file.
    *   Name it exactly `.gitignore` (make sure your OS doesn't add a `.txt` extension).
    *   Paste the `.gitignore` content provided above into this file and save it.

2.  **Create `README.md`:**
    *   In the same `infinite-canvas` folder, create another new plain text file.
    *   Name it exactly `README.md`.
    *   Paste the `README.md` content provided above into this file and save it.
    *   **Remember to replace `your-username`** in the `git clone` and the GitHub Pages URL sections with your actual GitHub username.

3.  **Add and Commit:**
    Now, go back to your terminal in the `infinite-canvas` directory:

    ```bash
    # Add the new files to Git
    git add .gitignore README.md

    # Commit these new files
    git commit -m "Add .gitignore and README.md files"
    ```

4.  **Push to GitHub:**
    ```bash
    # If you already have the remote set up from the previous step
    git push

    # If you are setting up the repo from scratch right now,
    # you'll do the init, remote add, branch, and push commands:
    # git init
    # git add .gitignore index.html README.md
    # git commit -m "Initial project setup with README and gitignore"
    # git branch -M main
    # git remote add origin https://github.com/your-username/infinite-canvas.git
    # git push -u origin main
    ```
