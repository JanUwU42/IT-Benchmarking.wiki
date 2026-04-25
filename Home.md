Welcome to the IT-Benchmarking wiki!

**Abgabe: 27.02.**

**Zwischenabgabe: 31.01.**

# Ressources
## Setup N8N & Ollama with a docker-compose
https://dev.to/apuchakraborty/the-ultimate-guide-to-running-n8n-with-ollama-llm-locally-using-docker-m5f

`docker-compose up -d`

Get access to Ollama shell: `sudo docker exec -it ollama bash`

## Python Stuff
sudo pacman -S python-pip
python -m venv venv
source venv/bin/activate.fish
pip install -r requirements.txt
python webhook_trigger.py

## LaTeX Editor
### Setup VS Code/Codium to work with LaTeX
https://mathjiajia.github.io/vscode-and-latex/

https://junruren.com/posts/2025/06/LaTeX-VSCode/

### Setup NeoVim to work with LaTeX
https://github.com/lervag/vimtex

https://www.dmsussman.org/resources/vimandlatex/

https://ejmastnak.com/tutorials/vim-latex/intro/

### Setup Zed to work with LaTeX
https://jocobo.leaflet.pub/3m5scfnuvek23

Example Settings for LaTeX in Zed:

````json
  "languages": {
    "LaTeX": {
      "soft_wrap": "editor_width",
    },
  },
  "lsp": {
    "texlab": {
      "settings": {
        "texlab": {
          "build": {
            "onSave": true,
            "executable": "latexmk",
            "args": ["-pdf", "%f"],
          },
        },
      },
    },
    "ltex": {
      "settings": {
        "ltex": {
          "language": "de-DE",
        },
      },
    },
  },
````

### Other LaTeX Editors
https://tex.stackexchange.com/questions/339/latex-editors-ides

https://www.scijournal.org/articles/best-latex-editors?utm_source=chatgpt.com

### Setup Tools to work with BibTex/BibLatex
https://www.overleaf.com/learn/latex/Bibliography_management_in_LaTeX

https://www.youtube.com/watch?v=bxXMZV9f9P8

## Setup LaTeX on Arch Linux
sudo pacman -S texlive-basic texlive-latex texlive-latexextra texlive-langgerman texlive-meta biber

## AI Research Tools
https://www.researchrabbit.ai/

https://openknowledgemaps.org/

https://www.perplexity.ai/


