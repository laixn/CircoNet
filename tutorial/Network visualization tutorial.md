# RingNet network visualization tutorial

## Quick start

[Open the example gene demo network](https://ringnet.rd.tuni.fi/cmt_figures/viewer.html?demo=1)

To open your own network or try a downloadable example, start from the [RingNet portal](https://ringnet.rd.tuni.fi).

| What you have | How to open it |
| --- | --- |
| A RingNet JSON file | Select **Import JSON** in the viewer to open the file locally. To try the workflow, open **Upload data → Download example data** and download **Gene JSON**. |
| A RingNet JSON file or a saved snapshot ZIP that you want to open through a session link | In **Upload data**, switch to **JSON / snapshot**. Drag the file into the upload area or select **browse files**, then click **Upload**. When the session is ready, select **Directed view** or **Undirected view**. |
| CSV data or an example dataset ZIP | In **Upload data**, use **CSV dataset**. Drop the archive or individual files into the upload area and check the file assignments. Click **Upload**, then **Run**. When processing finishes, open either network view. You can download example input archives under **Download example data**. |

## 1. Navigate the network

- Under **Filters & Style → Network and layout**, use **Network** to select a network or community. Use **Node degree range** to restrict nodes by connectivity. Apply the range to update the canvas, or reset it to clear the filter.
- **Layout** offers **ForceAtlas2**, **D3 Force**, **Circular**, and **Use supplied coordinates**. The first two run in a background worker. Changing the layout rearranges node positions.
- Drag the canvas to pan, scroll to zoom, and drag nodes to reposition them. Use **Fit view** to bring the network back into frame. The **Background** menu switches between **Black** and **White**.
- Search for a gene or node by name to focus on it and its neighborhood. Click a node to open its details, or click a ring sector to inspect the corresponding sample. The inspector has **Gene**, **Sample**, and **Scores** tabs.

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

## 3. Explore variation across samples

1. Enable **Pattern discovery** under **Filters & Style**.
2. Adjust **Data1 variation threshold** and **Data2 variation threshold** to refine the displayed variation. The sample-selection procedure retains up to eight samples per group.
3. Open **Scores** in the inspector to review the selected gene’s **Gene variation score**. To restrict the display by the weighted score, set **Minimum variation score**. Set it to zero to clear that filter.
4. Use **Calculate sample scores for this network** to calculate and inspect **Sample selection scores**. Gene scores describe variation at the node level, while sample scores describe the samples used in the selection workflow.

## 4. Customize colors and edges

- In **Colors & journal styles**, choose a journal palette or edit the negative, zero, and positive colors for each data layer. The available journal palettes are **NEJM**, **Nature Cancer**, **Lancet**, and **Science**. Select **Reset colors** to restore the RingNet defaults.
- Use **Group legend** to inspect sample-group colors when group information is available.
- Under **Edges and weights**, choose an **Edge normalization** scale and apply an **Edge value range** to filter connections. Enable **Color by interact_id** to color edges by interaction type when the data includes it. **Show interaction names or edge weights** displays the available edge labels.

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

Use **My data** to reopen one of the five most recent datasets stored in the current browser. Use the exported session JSON when you need to reopen the view later or on another browser. Existing RingNet snapshot ZIPs can still be opened through **Upload data → JSON / snapshot**.
