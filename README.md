# 🏢 **PlanXR**

A web-based interactive visualization system that transforms real estate projects into immersive digital experiences.  
Users can explore site plans, buildings, floors, and individual units through an intuitive clickable interface.

> 🚧 **Status: In Development** — The project currently supports basic navigation and interactivity, while more features and dynamic backend connectivity are planned.

---

## 🔥 Current Features
At this stage, the system enables:

1. **View site plan**
2. **Open a full building**
3. **Choose a floor**
4. **Select a unit**

Each clickable area is represented using custom-drawn SVG layers placed precisely over 3D / 2D floor and site plan images.

---

## 🧰 Tech Stack
| Technology | Usage |
|-----------|--------|
| **React + TypeScript (TSX)** | Main UI & project structure |
| **SVG (designed in Adobe Illustrator)** | Clickable overlays for buildings, floors & units |
| **3D floorplans (pre-made)** | Visual representation of units and compound |
| **Soon: Backend Integration** | Dynamic data instead of fixed static data |

---

## 🚀 Planned Features
- Backend with real estate API integration
- Dynamic unit info (status, price, type, area, etc.)
- Search & filtering for units within the compound
- Animations and smooth transitions between levels (site → building → floor → unit)
- Support for reservations & CRM workflow
- Admin panel for uploading plans and mapping SVGs
- Multi-compound support

---

## 📌 Roadmap Progress
| Feature | Status |
|---------|--------|
| Site plan viewer | ✅ Done |
| Building → Floor → Unit navigation | ⚠️ First version completed |
| Dynamic backend | 🔜 Next milestone |
| UI animations and transitions | 🔜 Planned |
| CRM / booking flow | 🔜 Planned |

---

## 🖼️ Visual Layer Strategy
All interactive clickable zones (buildings, floors, units) are:

- **Drawn manually using Adobe Illustrator**
- **Exported as SVG**
- **Mapped precisely over floorplan/siteplan images**
- **Converted into React components for interactivity**

This provides pixel-perfect selection while keeping performance lightweight.

---

### 💬 Contribution & Feedback
The project is currently in active development and feedback is welcome.  
After backend integration, the plan is to open parts of the repo for collaboration.

---

