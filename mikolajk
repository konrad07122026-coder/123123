import streamlit as st
import matplotlib.pyplot as plt
import matplotlib.patches as patches
import numpy as np
import random

# Konfiguracja strony Streamlit
st.set_page_config(page_title="Świąteczny Mikołaj", page_icon="🎅", layout="centered")

st.title("🎅 Świąteczny Mikołaj w Streamlit")
st.write("Użyj panelu bocznego po lewej stronie, aby zmienić wygląd Mikołaja i liczbę prezentów!")

# ==========================================
# PANEL BOCZNY (STEROWANIE)
# ==========================================
st.sidebar.header("🎨 Ustawienia rysunku")

# Wybór koloru skóry (paleta kolorów)
kolor_skory = st.sidebar.color_picker("Wybierz kolor skóry Mikołaja", "#FFD0A0")

# Wybór liczby prezentów w worku
liczba_prezentow = st.sidebar.slider("Liczba prezentów w worku", min_value=1, max_value=6, value=3)

# ==========================================
# FUNKCJE RYSUJĄCE
# ==========================================
def rysuj_kolo(ax, x, y, r, kolor):
    kolo = patches.Circle((x, y), r, color=kolor)
    ax.add_patch(kolo)

def rysuj_prostokat(ax, x, y, szer, wys, kolor):
    prostokat = patches.Rectangle((x, y), szer, wys, color=kolor)
    ax.add_patch(prostokat)

def rysuj_gwiazde(ax, x, y, rozmiar, kolor):
    gwiazda = patches.RegularPolygon(
        (x, y), 5, radius=rozmiar,
        orientation=np.pi / 2,
        color=kolor
    )
    ax.add_patch(gwiazda)

# ==========================================
# USTAWIENIA RYSUNKU
# ==========================================
fig, ax = plt.subplots(figsize=(8, 8))

ax.set_xlim(0, 10)
ax.set_ylim(0, 10)
ax.set_aspect('equal')
ax.axis('off')

# Świąteczne granatowe tło
ax.set_facecolor('#10264a')
fig.patch.set_facecolor('#10264a')

# ==========================================
# ŚNIEG NA TLE
# ==========================================
random.seed(10)

for i in range(100):
    x = random.uniform(0, 10)
    y = random.uniform(0, 10)
    rozmiar = random.uniform(0.015, 0.055)
    rysuj_kolo(ax, x, y, rozmiar, 'white')

# Gwiazdki na niebie
for i in range(15):
    x = random.uniform(0, 10)
    y = random.uniform(7, 10)
    rysuj_gwiazde(ax, x, y, 0.08, '#FFD700')

# ==========================================
# WOREK PREZENTÓW
# ==========================================
worek = patches.Ellipse(
    (7.5, 3.4), 2.8, 3.5,
    color='#8B4513',
    ec='#5C2E0B',
    linewidth=3
)
ax.add_patch(worek)

# Wiązanie worka
rysuj_prostokat(ax, 6.7, 5.0, 1.6, 0.25, '#D4AF37')

# Dynamiczne rysowanie prezentów w zależności od suwaka
kolory_prezentow = ['#00AA55', '#FFCC00', '#CC3333', '#0088FF', '#FF66B2', '#9933FF']
kolory_wstazek = ['white', 'red', 'gold', 'silver', 'cyan', 'yellow']

szer_prezentu = 1.6 / max(1, liczba_prezentow)
start_x = 6.7

for i in range(liczba_prezentow):
    px = start_x + i * szer_prezentu
    pz_szer = szer_prezentu * 0.9
    pz_wys = 0.7 + (i % 2) * 0.15
    kolor_p = kolory_prezentow[i % len(kolory_prezentow)]
    kolor_w = kolory_wstazek[i % len(kolory_wstazek)]
    
    # Prezent
    rysuj_prostokat(ax, px, 5.1, pz_szer, pz_wys, kolor_p)
    # Wstążka
    rysuj_prostokat(ax, px + pz_szer/2 - 0.06, 5.1, 0.12, pz_wys, kolor_w)

# ==========================================
# CIAŁO MIKOŁAJA – CZERWONY STRÓJ
# ==========================================
ubranie = patches.Ellipse(
    (4.5, 3.5), 3.2, 3.8,
    color='#C90024',
    ec='#800000',
    linewidth=3
)
ax.add_patch(ubranie)

# Biały pas na środku stroju
rysuj_prostokat(ax, 3.0, 3.4, 3.0, 0.35, 'white')
# Czarny pasek
rysuj_prostokat(ax, 3.0, 3.75, 3.0, 0.18, '#222222')
# Złota klamra
rysuj_prostokat(ax, 4.2, 3.65, 0.6, 0.4, '#FFD700')

# Guziki
for y in [4.2, 4.7, 5.2]:
    rysuj_kolo(ax, 4.5, y, 0.09, 'gold')

# ==========================================
# GŁOWA MIKOŁAJA
# ==========================================
# Twarz
rysuj_kolo(ax, 4.5, 6.5, 1.15, kolor_skory)

# Uszy
rysuj_kolo(ax, 3.4, 6.5, 0.25, kolor_skory)
rysuj_kolo(ax, 5.6, 6.5, 0.25, kolor_skory)

# Oczy
rysuj_kolo(ax, 4.1, 6.65, 0.09, 'black')
rysuj_kolo(ax, 4.9, 6.65, 0.09, 'black')

# Nos
rysuj_kolo(ax, 4.5, 6.35, 0.18, '#E87963')

# Uśmiech
usmiech = patches.Arc(
    (4.5, 6.15), 0.65, 0.4,
    theta1=200, theta2=340,
    color='black', linewidth=2
)
ax.add_patch(usmiech)

# ==========================================
# BRODA MIKOŁAJA
# ==========================================
broda = patches.Polygon(
    [
        (3.5, 6.0),
        (5.5, 6.0),
        (5.3, 5.4),
        (4.9, 4.8),
        (4.5, 4.5),
        (4.1, 4.8),
        (3.7, 5.4)
    ],
    color='white',
    ec='#DDDDDD',
    linewidth=2
)
ax.add_patch(broda)

for x, y, r in [
    (3.7, 5.8, 0.35),
    (4.1, 5.5, 0.4),
    (4.9, 5.5, 0.4),
    (5.3, 5.8, 0.35),
    (4.5, 5.1, 0.45)
]:
    rysuj_kolo(ax, x, y, r, 'white')

# Wąsy
rysuj_kolo(ax, 4.15, 6.05, 0.25, 'white')
rysuj_kolo(ax, 4.85, 6.05, 0.25, 'white')

# ==========================================
# CZERWONA CZAPKA MIKOŁAJA
# ==========================================
czapka = patches.Polygon(
    [
        (3.45, 7.2),
        (3.7, 8.5),
        (5.5, 7.2)
    ],
    color='#D60025',
    ec='#99001B',
    linewidth=2
)
ax.add_patch(czapka)

rysuj_prostokat(ax, 3.35, 7.1, 2.3, 0.3, 'white')
rysuj_kolo(ax, 3.7, 8.5, 0.3, 'white')

# ==========================================
# RĘCE MIKOŁAJA
# ==========================================
lewy_rekaw = patches.Ellipse(
    (2.9, 4.2), 0.8, 2.0,
    angle=30, color='#C90024'
)
ax.add_patch(lewy_rekaw)

prawy_rekaw = patches.Ellipse(
    (6.1, 4.2), 0.8, 2.0,
    angle=-30, color='#C90024'
)
ax.add_patch(prawy_rekaw)

rysuj_kolo(ax, 2.5, 3.5, 0.3, kolor_skory)
rysuj_kolo(ax, 6.5, 3.5, 0.3, kolor_skory)

# ==========================================
# OZDOBY ŚWIĄTECZNE
# ==========================================
ax.text(
    5, 9.3,
    'WESOŁYCH ŚWIĄT!',
    fontsize=20,
    color='gold',
    ha='center',
    fontweight='bold'
)

for x in [1, 2, 8.5, 9]:
    rysuj_gwiazde(ax, x, 1, 0.2, 'gold')

rysuj_prostokat(ax, 0, 0, 10, 0.35, 'white')

# Wyświetlenie wykresu Matplotlib w Streamlit
st.pyplot(fig)
