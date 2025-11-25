Descrieți diferențele dintre iluminarea așa cum funcționează în lumea
reală și modelul de iluminare utilizat de OpenGL.
-Lume reală: iluminare fizică, reflexii multiple, umbre naturale, interacțiuni complexe ale luminii.
-OpenGL: model simplificat (Phong), fără reflexii multiple, fără umbre reale, doar calcule locale pe bază de normale și materiale.

Câte surse de lumină sunt suportate în implementarea curentă a
OpenGL cu ajutorul framework-ului OpenTK?
- 8 surse de lumină (GL_LIGHT0 – GL_LIGHT7)

Definiți iluminarea de material și specificați unde și când este
utilizată aceasta.
-Materialul definește cum reflectă obiectul lumina (ambient, difuz, specular, luciu).
-Folosită când iluminarea OpenGL este activată, pentru calculul culorii finale a obiectului.

Care este efectul asupra diverselor obiecte la activarea unei surse de
lumină secundare (per pct. 3), comparativ cu utilizarea unei singure
surse de lumină?
-Obiectele sunt luminate din mai multe direcții.
-Zonele întunecate devin vizibile.
-Scena devine mai uniform iluminată și mai realistă.