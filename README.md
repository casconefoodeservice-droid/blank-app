import streamlit as st
import pytesseract
from PIL import Image
import pandas as pd
import re
import os
from datetime import datetime
import unicodedata

st.set_page_config(page_title="Variazioni Prezzi v3.1", layout="wide")
st.title("📊 Variazioni Prezzi – v3.1 (Fornitore Unico)")

DATA_FILE = "storico.csv"

def normalize_text(s):
    s = s.lower().strip()
    s = unicodedata.normalize('NFKD', s).encode('ascii', 'ignore').decode('ascii')
    s = re.sub(r"\s+", " ", s)
    return s

def load_history():
    if os.path.exists(DATA_FILE):
        return pd.read_csv(DATA_FILE)
    return pd.DataFrame(columns=["data", "prodotto_raw", "prodotto_key", "unita", "prezzo_unitario"])

def save_history(df):
    df.to_csv(DATA_FILE, index=False)

def extract_text_from_image(image):
    return pytesseract.image_to_string(image, lang="ita")

def parse_table_lines(text):
    lines = [l.strip() for l in text.split("\n") if l.strip()]
    rows = []

    for line in lines:
        # pattern: DESCRIZIONE ... PZ/KG QTA CODICI PREZZO_UNIT TOTALE
        # catturiamo: descrizione, unita, prezzo unitario
        m = re.search(r"(.+?)\s+(PZ|KG)\s+[\d.,]+\s+.*?\s+(\d+[.,]\d{2})\s+(\d+[.,]\d{2})$", line)
        if m:
            descrizione = m.group(1).strip()
            unita = m.group(2)
            prezzo_unit = float(m.group(3).replace(",", "."))
            rows.append((descrizione, normalize_text(descrizione), unita, prezzo_unit))
    return rows

history = load_history()

with st.expander("⚙️ Impostazioni"):
    soglia_alert = st.slider("🔔 Avvisa se aumento oltre (%)", 1, 30, 8)
    prodotto_grafico = st.text_input("📊 Grafico prodotto (scrivi parte del nome)")
    if st.button("🧹 Reset storico"):
        if os.path.exists(DATA_FILE):
            os.remove(DATA_FILE)
        st.experimental_rerun()

uploaded_file = st.file_uploader("📸 Carica la foto della fattura", type=["jpg", "png", "jpeg"])

if uploaded_file:
    image = Image.open(uploaded_file)
    st.image(image, caption="Fattura caricata", use_column_width=True)

    with st.spinner("🔍 Lettura fattura..."):
        text = extract_text_from_image(image)

    st.subheader("📄 Testo estratto (debug)")
    st.text(text)

    rows = parse_table_lines(text)

    if not rows:
        st.error("❌ Non sono riuscito a leggere le righe. Prova una foto più dritta e luminosa.")
    else:
        df_new = pd.DataFrame(rows, columns=["prodotto_raw", "prodotto_key", "unita", "prezzo_unitario"])
        df_new["data"] = datetime.now().strftime("%Y-%m-%d")
        df_new = df_new[["data", "prodotto_raw", "prodotto_key", "unita", "prezzo_unitario"]]

        st.subheader("🧾 Righe trovate (prezzo unitario)")
        st.dataframe(df_new[["prodotto_raw", "unita", "prezzo_unitario"]], use_container_width=True)

        if not history.empty:
            last_date = history["data"].max()
            df_last = history[history["data"] == last_date]

            merged = pd.merge(
                df_new, df_last,
                on=["prodotto_key", "unita"],
                how="left",
                suffixes=("_nuovo", "_vecchio")
            )

            merged["variazione_%"] = (
                (merged["prezzo_unitario_nuovo"] - merged["prezzo_unitario_vecchio"])
                / merged["prezzo_unitario_vecchio"] * 100
            )

            st.subheader("📈 Confronto con fattura precedente (prezzo unitario)")
            st.dataframe(
                merged[[
                    "prodotto_raw_nuovo",
                    "unita",
                    "prezzo_unitario_vecchio",
                    "prezzo_unitario_nuovo",
                    "variazione_%"
                ]],
                use_container_width=True
            )

            alert = merged[merged["variazione_%"] > soglia_alert]
            if not alert.empty:
                st.error("🔔 Aumenti importanti rilevati!")
                st.dataframe(alert[["prodotto_raw_nuovo", "variazione_%"]], use_container_width=True)

        history = pd.concat([history, df_new], ignore_index=True)
        save_history(history)
        st.success("✅ Fattura salvata nello storico!")

# 📊 Grafico andamento prezzi (prezzo unitario)
if prodotto_grafico and not history.empty:
    key = normalize_text(prodotto_grafico)
    df_prod = history[history["prodotto_key"].str.contains(key, na=False)]
    if not df_prod.empty:
        st.subheader(f"📊 Andamento prezzo unitario: {prodotto_grafico}")
        pivot = df_prod.pivot_table(index="data", values="prezzo_unitario", aggfunc="mean")
        st.line_chart(pivot)
    else:
        st.info("Nessun dato per questo prodotto.")

# 📤 Export Excel
if not history.empty:
    st.download_button(
        "📤 Scarica report Excel",
        data=history.to_csv(index=False).encode("utf-8"),
        file_name="storico_prezzi_unitari.csv",
        mime="text/csv"
    )
