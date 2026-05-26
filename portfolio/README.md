# My Portfolio Website

A personal portfolio website I built using Flask, HTML, CSS, and JavaScript.
Still working on it and adding things as I learn more!

---

## What's inside

```
portfolio/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    ├── css/
    │   └── style.css
    ├── js/
    │   └── main.js
    └── img/
        └── (put your photo here)
```

---

## How to run it

Make sure you have Python installed first.

```bash
# clone or download the project, then go inside the folder
cd portfolio

# create a virtual environment
python -m venv venv

# activate it
venv\Scripts\activate        # if you're on Windows
source venv/bin/activate     # if you're on Mac or Linux

# install flask
pip install -r requirements.txt

# run the app
python app.py
```

Now open your browser and go to **http://127.0.0.1:5000**

---

## Things I still need to update

- [ ] Add my actual photo inside `static/img/` as `photo.jpg`
- [ ] Add my real LinkedIn URL
- [ ] Update my email address
- [ ] Add my resume PDF as `static/resume.pdf`
- [ ] Replace placeholder project cards with real ones
- [ ] Add more projects as I build them

---

## Built with

- Python / Flask
- HTML & CSS (no frameworks, just plain CSS)
- JavaScript (vanilla)
- Google Fonts — Syne + DM Sans
- Tabler Icons

---

## Notes to self

- To add a new project just copy one of the `.proj-card` blocks in `index.html` and edit the title, description and tags
- To change the typing text animation edit the `phrases` array in `main.js`
- To change colors edit the `:root` variables at the top of `style.css`
- Contact form currently just logs to the terminal — need to set up email later

