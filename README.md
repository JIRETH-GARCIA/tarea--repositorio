git clone https://github.com/TU-USUARIO/tarea-repositorio.git
cd tarea-repositorio
echo "Este es mi archivo de texto para la tarea de GitHub." > archivo.txt
git add archivo.txt
git commit -m "Agrego archivo de texto inicial"
git push origin main
echo "Segunda línea añadida para cumplir con los commits." >> archivo.txt
git add archivo.txt
git commit -m "Actualizo archivo con segunda línea"
git push origin main
echo "#Tarea: Repositorio Personal en GitHub

Este repositorio fue creado como parte de la actividad escolar para practicar el uso de GitHub.  
Incluye un archivo de texto y al menos dos commits registrados.
- archivo.txt: Documento de texto requerido por la actividad.
- Historial de commits: mínimo dos cambios registrados.
Jireth
" > README.md
git add README.md
git commit -m "Agrego README.md con descripción"
git push origin main
