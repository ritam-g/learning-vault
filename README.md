<div align="center">

# 📖 Learning Vault

</div>

---

## 📌 About

- A personal repo for learning new topics
- One folder per topic
- Every topic has the same 2 files: an explanation and a diagram

---

## 🗂️ Structure

```
learning-vault/
├── README.md
├── ai-memory/
│   ├── notes.md
│   └── diagram.excalidraw
├── session-management/
│   ├── notes.md
│   └── diagram.excalidraw
└── aws/
    ├── notes.md
    └── diagram.excalidraw
```

| File                 | Purpose                                                               |
| -------------------- | --------------------------------------------------------------------- |
| `notes.md`           | The explanation, in short bullets                                     |
| `diagram.excalidraw` | The visual diagram (open at [excalidraw.com](https://excalidraw.com)) |

---

## 📚 Topics

| # | Date       | Topic                                    | Notes                                | Diagram                                          |
| - | ---------- | ---------------------------------------- | ------------------------------------ | ------------------------------------------------ |
| 1 | 2026-11-26 | How AI remembers users across chats      | [notes](ai-memory/notes.md)          | [diagram](ai-memory/diagram.excalidraw)          |
| 2 | 2026-12-03 | Session management: user id vs socket id | [notes](session-management/notes.md) | [diagram](session-management/diagram.excalidraw) |
| 3 | 2026-12-22 | AWS networking                           | [notes](aws/notes.md)                | [diagram](aws/diagram.excalidraw)                |

---

## ➕ Add a new topic

```powershell
# STEP 1: Set the topic name
$t = "your-topic-name"

# STEP 2: Create the folder and the 2 files
mkdir $t
ni "$t\notes.md"
ni "$t\diagram.excalidraw"
```

Then add one new row to the **Topics** table above.

---

## 🖼️ Open a diagram

- Go to [excalidraw.com](https://excalidraw.com)
- Menu → **Open** → pick `diagram.excalidraw`
- Edit, then save over the same file

---

<div align="center">

Made for learning, one topic at a time.

</div>