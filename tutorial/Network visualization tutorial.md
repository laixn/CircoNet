# RingNet network visualization tutorial

## Quick start

Select **Open demo example** in the [RingNet portal](https://ringnet.rd.tuni.fi) to explore a network without uploading files. 

You can also [open the gene network demo directly](https://ringnet.rd.tuni.fi/cmt_figures/viewer.html?demo=1).

<img width="993" height="873" alt="RingNet Data Workspace showing complete CSV datasets (1), ready-to-view JSON examples (2), and the dataset upload area (3)." src="https://github.com/user-attachments/assets/e4770319-b717-49a7-bebd-59f6a7a620d3" />

*RingNet Data Workspace. The numbered areas correspond to the options below.*

1. **Download a complete CSV dataset (①).** Under **Download example data**, choose **Gene network ZIP**, **Patient network ZIP**, **Single-cell network ZIP**, or **Numeric example ZIP** to try the full analysis workflow. Upload the downloaded archive under **CSV dataset** as described in option ③. The same panel also links to tutorials for preparing gene, patient, and single-cell data.
2. **Open a ready-to-view network (②).** Download **Gene JSON**, **Patient JSON**, or **Single-cell JSON**. To open it locally, select **Import JSON** in the viewer. To create a session link, switch to **JSON / snapshot** in the Data Workspace, drop or browse for the file, and click **Upload**. Use this same upload tab for a saved RingNet snapshot ZIP. When the session is ready, select **Directed view** or **Undirected view**.
3. **Build a network from a ZIP or individual files (③).** Under **CSV dataset**, drop an archive or individual CSV/TSV files into **Drop a dataset ZIP or files**, or select **Upload your files** to browse. Review which input slot RingNet assigns to each file. Click **Upload** to transfer the files, then **Run** to build the network. When processing finishes, select a view to open it in a new tab.

### Check the CSV file assignments

RingNet can match files by their numbered prefixes, filenames, or column headings. Use the table to check the assignments before uploading, especially when numeric matrices have generic file names.

| Prefix | Input slot |
| --- | --- |
| `00` | Edges |
| `01` | Nodes |
| `02` | Node groups (optional) |
| `03` | Data 1 |
| `04` | Data 2 |
| `05` | Data 3 |
| `06` | Data 4 |
| `07` | Sample groups |

Unlabeled numeric matrices fill available data slots in filename order. Check that each matrix is assigned to the layer you intend to visualize.

## Navigate the network

The RingNet viewer has three main areas, marked ①–③ in the screenshot.

1. **Filters & Style (①).** Under **Network and layout**, use **Network** to select a network or community. To filter nodes by connectivity, set **Node degree range** and select **Apply degree range**. Select **Reset degree range** to clear the filter. Under **Layout**, choose **ForceAtlas2**, **D3 Force**, **Circular**, or **Use supplied coordinates**. ForceAtlas2 and D3 Force calculate node positions in a background worker. This panel also contains controls for node values, pattern discovery, and colors.
2. **Network canvas and toolbar (②).** Drag the background to pan, scroll to zoom, and drag individual nodes to reposition them. Select **Fit view** to bring the network back into frame. Use **Background** to switch between **Black** and **White**, and **View** to switch between **Directed** and **Undirected**. Open **Export** to save a PNG, an SVG, or the current session as JSON.
3. **Inspector (③).** Search for a gene ID in the top search bar to focus on the matching node and its neighborhood. Click a node to open its details, or click a ring sector to inspect the corresponding sample. The screenshot shows **TP53** selected in the demo network.

| Tab | What it shows |
| --- | --- |
| **Gene** | The selected gene’s multi-omics profile and network details. |
| **Sample** | Measurements for the selected sample. |
| **Scores** | The gene variation score and controls for calculating sample selection scores. |

<img width="1887" height="933" alt="image" src="https://github.com/user-attachments/assets/4118a654-f31a-44b2-ad91-b05c8728f818" />



## 2. Configure data layers and filter node values

The inspector lists the rings from outermost to innermost as **Group → Data1 → Data2 → Data3 → Data4**. Each data layer represents the values provided for that slot.

| Layer | Example in a gene network |
| --- | --- |
| Group | Sample stage or class |
| Data1 | Gene expression |
| Data2 | DNA methylation |
| Data3 | Copy-number variation |
| Data4 | Single-nucleotide variation |

In **Node value range**, select a data layer and a normalization scale. **Raw** shows the supplied values, **Min–max** maps values to a 0–1 scale, and **Z-score** expresses values relative to their mean in standard-deviation units. Enter a range and select **Apply node value range**. A node is shown when at least one displayed sample has a value inside the applied range. Use **Reset node value range** to clear the filter.

<img width="289" height="552" alt="image" src="https://github.com/user-attachments/assets/b1f66574-a56d-4e92-b8f6-1923bc79b862" />


## 3. Explore variation across samples

1. Enable **Pattern discovery** under **Filters & Style**.
2. Adjust **Data1 variation threshold** and **Data2 variation threshold** to refine the displayed variation. The sample-selection procedure retains up to eight samples per group.
3. Open **Scores** in the inspector to review the selected gene’s **Gene variation score**. To restrict the display by the weighted score, set **Minimum variation score**. Set it to zero to clear that filter.
4. Use **Calculate sample scores for this network** to calculate and inspect **Sample selection scores**. Gene scores describe variation at the node level, while sample scores describe the samples used in the selection workflow.
<img width="1601" height="927" alt="image" src="https://github.com/user-attachments/assets/326b8f31-ca66-494c-9d25-a4091527c2bc" />

## 4. Customize colors and edges

- In **Colors & journal styles**, choose a journal palette or edit the negative, zero, and positive colors for each data layer. The available journal palettes are **NEJM**, **Nature Cancer**, **Lancet**, and **Science**. Select **Reset colors** to restore the RingNet defaults.
- Use **Group legend** to inspect sample-group colors when group information is available.
- Under **Edges and weights**, choose an **Edge normalization** scale and set an **Edge value range**. Select **Apply edge value range** to filter connections or **Reset edge value range** to clear the filter. Enable **Color by interact_id** to color edges by interaction type when the data includes it. **Show interaction names or edge weights** displays the available edge labels.

<img width="1603" height="893" alt="image" src="https://github.com/user-attachments/assets/9a89efb8-81fb-4c83-88b4-0ee49271de8d" />

## 5. Switch between directed and undirected views

The upload results offer **Directed view** and **Undirected view**. You can also switch modes inside the viewer using the **View** menu.

| View | When to use it |
| --- | --- |
| **Directed** | Explore source-to-target relationships, such as regulation or signaling. Arrows show the direction of interactions. |
| **Undirected** | Explore relationships such as similarity or co-expression without displaying direction. |

## 6. Export and reopen your work

| Export option | Output |
| --- | --- |
| **PNG · Current view** | A raster image of the current view |
| **SVG · Full network** | A vector image of the network for editing or publication |
| **JSON · Current session** | A session file that can be reopened in RingNet to restore the view and its settings |

Use **My data** to reopen one of the five most recent datasets stored in the current browser. To reopen a saved view later or in another browser, export **JSON · Current session**, then open the file with **Import JSON**. Existing RingNet snapshot ZIPs can still be opened through **Upload data → JSON / snapshot**.
<img width="1360" height="875" alt="image" src="https://github.com/user-attachments/assets/f39e5578-a035-4df2-81c8-543391d4b3b0" />
