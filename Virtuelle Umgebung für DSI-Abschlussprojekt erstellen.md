# falls alte venv gelöscht, pip-cache leeren
pip cache purge

# Virtuelle Umgebung für DSI-Abschlussprojekt
python -m venv dsi_env

# DSI Environment aktivieren
.\dsi_env\Scripts\activate

# DSI Environment aktivieren git bash
source dsi_env/Scripts/activate

# pip updaten
python -m pip install --upgrade pip

# Saubere Bibliotheken-Installation
pip install -r requirements.txt