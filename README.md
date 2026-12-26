# Robotics Club Tasks and MRI Supply Chain Optimization

This repository contains two independent sets of work. The Robotics Club submissions cover grid navigation, computer vision, and feedback control. The Python files model sourcing and shipping decisions for MRI manufacturing.

## Robotics Club submissions

| Task | What to look for |
|---|---|
| [Task 4](TASK_4%20SWARAJ.pdf) | Project preferences and interest in rover systems, controls, and space communication |
| [Task 6](TASK_6%20swaraj.pdf) | Handwritten control-system calculations and step-by-step reduction of feedback block diagrams |
| [Task 7A](TASK_7%20SWARAJ%20A.docx) | A Python breadth-first search for a shortest path across a grid |
| [Task 7B](TASK_7%20SWARAJ%20B.docx) | An OpenCV example that finds and draws contours in a grid image |

In Task 7A, the search starts in the upper-left corner and explores four directions. It visits cells marked `Y` and records each cell’s predecessor to reconstruct the route to the lower-right corner. Task 7B takes a separate image input, converts it to grayscale, smooths it, and applies a threshold before detecting contours.

## MRI supply chain model

The Gurobi model considers **16 countries and 12 MRI parts**, including gradient coils, amplifiers, and the patient table. It minimizes total cost by combining decisions about where to source components, how much to ship, and whether to use air or sea freight.

The bill of materials links component demand to part production. Binary variables represent sourcing and transport choices, while continuous variables represent quantities. The objective includes purchasing, setup, labour, packaging, integration, and freight costs.

- [sets.py](sets.py) defines the decision variables, constraints, and objective.
- [para.py](para.py) lists cost multipliers and transport data.
- [final_model.lp](final_model.lp) contains the exported optimization model.

To solve the model locally, install `gurobipy`, configure a Gurobi license that supports the model size, and run `python sets.py`.
