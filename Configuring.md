## **Configuration and First Launch**

Default settings are stored in the `/etc/hypr-dock` directory (created during installation).
On first launch, a user configuration file is created in `~/.config/hypr-dock` by copying from the system directory.

The dock can launch even in the absence of a configuration file and theme. In this case, hardcoded default settings and the standard GTK theme will be used. However, in this mode, window indicators will not be displayed.

## **Hypr-Dock Configuration Parameters**

#### **Section: [General]**

| Parameter | Description | Allowed Values | Default Value | Current Value |
| :--- | :--- | :--- | :--- | :--- |
| **CurrentTheme** | Current visual theme. | Theme name (string) | - | `lotos` |
| **IconSize** | Size of icons in pixels. | Number (px) | `23` | `23` |
| **Layer** | Window layer for display. | `background`, `bottom`, `top`, `overlay` | `top` | `top` |
| **Exclusive** | Exclusive zone (dock reserves space, blocking other windows). | `true`, `false` | `true` | `true` |
| **SmartView** | Smart hiding (automatically hide the dock). | `true`, `false` | `false` | `false` |
| **Position** | Dock position on the screen. | `top`, `bottom`, `left`, `right` | `bottom` | `bottom` |
| **AutoHideDelay** | Delay before hiding the dock (only when `SmartView=true`). | Number (milliseconds) | `400` | `400` |
| **SystemGapUsed** | Use the system gap. | `true`, `false` | `true` | `true` |
| **Margin** | Margin from the edge of the screen. | Number (px) | `8` | `8` |
| **ContextPos** | Distance of the context menu from the dock window. | Number (px) | `5` | `5` |

#### **Section: [General.preview]** (Window Previews)

| Parameter | Description | Allowed Values | Default Value | Current Value |
| :--- | :--- | :--- | :--- | :--- |
| **Mode** | Window thumbnail mode. | `none`, `live`, `static` | `none` | `none` |
| **FPS** | Frames per second for **live** preview mode. | Number (0 - ∞) | `30` | `30` |
| **BufferSize** | Buffer size for live preview. | Number (1 - 20) | `5` | `5` |
| **ShowDelay** | Delay before showing the preview. | Number (milliseconds) | `500` | `500` |
| **HideDelay** | Delay before hiding the preview. | Number (milliseconds) | `350` | `350` |
| **MoveDelay** | Delay for updating the preview on mouse movement. | Number (milliseconds) | `100` | `100` |


#### **Explanation of Preview Modes (`Mode`):**
*   **`none`** — Preview disabled, text menus are shown.
*   **`static`** — Shows the last captured window frame (stable mode).
*   **`live`** — Real-time streaming of window content (**experimental, may be unstable**).

#### **Important Warning:**
**_BY SETTING `Mode` TO `live` OR `static` YOU AGREE TO THE CAPTURE OF WINDOW CONTENTS._**
**_THE "HYPR-DOCK" PROGRAM DOES NOT COLLECT, STORE, OR TRANSMIT ANY DATA._**
**_WINDOW CAPTURE OCCURS ONLY FOR THE DURATION OF THE THUMBNAIL DISPLAY!_**

---

## **Hypr-Alttab Configuration Parameters**

#### **Section: [General]**

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `widthPercent` | `100` | Width of the overlay (screen percentage) |
| `heightPercent`| `60` | Height of the overlay |
| `previewWidth` | `400` | Width of individual workspace cards (px) |
| `cycleWorkspaces`| `true` | Cycle strictly between workspace cards |