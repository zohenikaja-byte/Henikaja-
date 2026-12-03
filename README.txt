from pathlib import Path

src = Path("/mnt/data/Texte collé.txt")
html = src.read_text(encoding="utf-8")

html = html.replace(
    '<img src="henikaja.jpg" alt="Portrait professionnel de Henikaja \'Ntsoa">',
    '<img src="Photo%20de%20Henikaja.png" alt="Portrait professionnel de Henikaja \'Ntsoa">'
)

html = html.replace(
    '<p class="lead">Deux exemples de vidéos réalisées et présentées dans mon portfolio.</p>',
    '<p class="lead">Trois exemples de vidéos réalisées et présentées dans mon portfolio.</p>'
)

old = '''          </article>
        </div>
      </div>
    </section>

    <section class="section-wrap section" id="formation">'''

new = '''          </article>
          <article class="work-card">
            <video controls preload="metadata" playsinline>
              <source src="Henikaja_REMIX_2.mp4" type="video/mp4">
              Votre navigateur ne prend pas en charge la lecture vidéo.
            </video>
            <h3>Henikaja REMIX 2</h3>
            <p>Vidéo de présentation.</p>
            <a class="work-link" href="Henikaja_REMIX_2.mp4" target="_blank" rel="noopener">Ouvrir la vidéo ↗</a>
          </article>
        </div>
      </div>
    </section>

    <section class="section-wrap section" id="formation">'''

if old not in html:
    raise ValueError("Impossible de repérer l'emplacement exact pour ajouter la troisième vidéo.")

html = html.replace(old, new, 1)

out = Path("/mnt/data/index.html")
out.write_text(html, encoding="utf-8")
print(f"Fichier créé : {out}")
print("Modifications : photo remplacée dans le chemin HTML ; vidéo Henikaja_REMIX_2.mp4 ajoutée après les deux vidéos existantes.")
