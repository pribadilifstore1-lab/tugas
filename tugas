
import streamlit as st
import qrcode
from io import BytesIO
from PIL import Image
from urllib.parse import urlparse

# Konfigurasi halaman
st.set_page_config(
    page_title="QR Code Generator",
    page_icon="📱",
    layout="centered"
)

# CSS tampilan
st.markdown("""
<style>
.main {
    background-color: #f5f7fb;
}
.title {
    text-align: center;
    color: #2563eb;
    font-size: 32px;
    font-weight: bold;
}
.subtitle {
    text-align: center;
    color: #888;
}
.stButton>button {
    width: 100%;
    border-radius: 10px;
    height: 45px;
    background-color: #2563eb;
    color: white;
    font-weight: bold;
}
</style>
""", unsafe_allow_html=True)

# Judul aplikasi
st.markdown(
    '<div class="title">📱 QR CODE GENERATOR</div>',
    unsafe_allow_html=True
)

st.markdown(
    '<div class="subtitle">Generator QR Code dari Teks atau URL</div>',
    unsafe_allow_html=True
)

st.write("---")

# Input data
st.subheader("📝 Masukkan Data")

jenis = st.radio(
    "Pilih jenis QR Code:",
    ["Teks", "URL / Website"],
    horizontal=True
)

if jenis == "Teks":
    data = st.text_area(
        "Masukkan teks:",
        placeholder="Contoh: Selamat Datang di Aplikasi QR Code"
    )
else:
    data = st.text_input(
        "Masukkan URL:",
        placeholder="https://www.google.com"
    )

# Pengaturan QR Code
st.subheader("🎨 Pengaturan QR Code")

col1, col2 = st.columns(2)

with col1:
    warna_qr = st.color_picker(
        "Warna QR Code",
        "#000000"
    )

with col2:
    warna_bg = st.color_picker(
        "Warna Background",
        "#FFFFFF"
    )

ukuran = st.slider(
    "Ukuran QR Code",
    min_value=5,
    max_value=20,
    value=10
)

# Tombol generate
if st.button("🚀 GENERATE QR CODE"):

    if not data.strip():
        st.warning("Silakan masukkan teks atau URL terlebih dahulu!")

    elif jenis == "URL / Website" and not (
        urlparse(data.strip()).scheme in ("http", "https")
        and urlparse(data.strip()).netloc
    ):
        st.error("URL harus menggunakan alamat yang valid, diawali http:// atau https://")

    else:
        try:
            # Membuat QR Code
            qr = qrcode.QRCode(
                version=None,
                error_correction=qrcode.constants.ERROR_CORRECT_H,
                box_size=ukuran,
                border=4
            )

            qr.add_data(data.strip())
            qr.make(fit=True)

            # Membuat gambar QR Code
            gambar = qr.make_image(
                fill_color=warna_qr,
                back_color=warna_bg
            ).convert("RGB")

            # Simpan gambar ke memori
            buffer = BytesIO()
            gambar.save(buffer, format="PNG")
            buffer.seek(0)

            # Menampilkan hasil
            st.success("QR Code berhasil dibuat!")

            st.subheader("📷 Hasil QR Code")

            st.image(
                gambar,
                caption="Scan QR Code menggunakan kamera HP",
                use_container_width=True
            )

            # Tombol download
            st.download_button(
                label="⬇️ DOWNLOAD QR CODE (PNG)",
                data=buffer.getvalue(),
                file_name="qr_code.png",
                mime="image/png",
                use_container_width=True
            )

            st.info("QR Code siap digunakan!")

        except Exception as e:
            st.error(f"Terjadi kesalahan: {e}")

st.write("---")

# Footer
st.markdown(
    "<center>© 2026 QR Code Generator | Dibuat dengan Python & Streamlit</center>",
    unsafe_allow_html=True
)
