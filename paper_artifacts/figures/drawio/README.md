# Manuscript figure source index

The source of truth for figure inclusion is `../../main.tex`. Every active
manuscript figure is exported from the canonical editable Draw.io source listed
below. Run `../../../code/generate_drawio_manuscript_figures.py` to rebuild
Figures 2, 3, 5, and 6 before exporting them with Draw.io. Figures 1 and 4 are
manually edited canonical sources and must not be overwritten by the generator.

| Figure | Section | Content | Active manuscript source | Draw.io status |
|---|---|---|---|---|
| 1 | 3.1 | Fixed production and proposed mobile production | `../system_process_diagram.pdf` | `system_process_diagram.drawio` |
| 2 | 4.1 | Untimed routes represented by the stored state | `../solution_representation.pdf` | `solution_representation.drawio` |
| 3 | 4.2 | Precedence-graph decoder | `../precedence_dag_decoder.pdf` | `precedence_dag_decoder.drawio` |
| 4 | 4.4 | Transfer-node and assignment operators | `../DstructureOperator.pdf` | `DstructureOperator.drawio` |
| 5 | 4.4 | Route-order operators | `../order_operator.pdf` | `order_operator.drawio` |
| 6 | 5.4 | Representative route and production timeline | `../empirical_representative_route_timeline.pdf` | `empirical_representative_route_timeline.drawio` |

Open a `.drawio` file in the Draw.io desktop application or at diagrams.net.
Approved changes must be applied to the canonical Draw.io source and exported
to the corresponding PDF before compiling the manuscript.

## Editing and version-control procedure

1. Edit the active manuscript source listed in the table.
2. Preserve the limited-colour visual grammar below and never distinguish a
   concept by colour alone.
   Use Times New Roman for all figure text and square, 90-degree corners for
   every rectangular element.
3. Export or compile the revised figure for visual review.
4. Compile `../../main.tex` and inspect the affected page in greyscale.
5. Keep temporary exports outside this directory; this directory should contain
   only the canonical editable files and this index.

The diagrams use two muted accent colours together with redundant shapes and
line patterns. Muted blue (`#4C78A8`, light fill `#DCE6F1`) highlights main-route,
stored, travel, or newly changed elements. Muted amber (`#C58C3A`, light fill
`#F4E4C1`) highlights handovers, assignments, and processing relations. Neutral
grey and white are used for all remaining elements. Solid versus dashed or
dotted lines, rectangles versus diamonds or circles, double outlines, and
crosses preserve every distinction when the figure is printed in greyscale.
In Figures 4 and 5, labelled transition arrows separate before and after
states; smaller connectors within a state show route order or assignment and
must not be reused as state-transition symbols.

Only the files listed in the table are active manuscript figures. Other files
in the figure directories are retained as historical or diagnostic artifacts.
