# 🧠 Ollama Custom Model Builder

This project allows you to **create and manage a custom Ollama model** using a simple **npm command**.  
You can define your model inside a `Modelfile` and build it locally with `npm t`.

---

## 📦 Prerequisites

Before getting started, make sure you have the following installed:

- 🧰 **Ollama** → [Download Ollama](https://ollama.com/download)
- 💻 **Node.js** (v16 or higher)
- 📄 A valid `Modelfile` in your project directory

---


# 🧠 Create Ollama Model from Modelfile

To create a custom model using your `Modelfile`, run the following command in your terminal:

```bash
ollama create <ModelName> -f Modelfile

