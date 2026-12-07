# Yapay Zeka (Ollama + Web Arama)

## 1. Bilgisayar
1. ollama.com adresinden Ollama kurun, sonra: `ollama pull llama3.2`
2. Ağa açın. Ollama açıksa kapatın.
   - Windows (PowerShell): `$env:OLLAMA_HOST="0.0.0.0"; ollama serve`
   - Mac/Linux: `OLLAMA_HOST=0.0.0.0 ollama serve`
3. Bilgisayarın yerel IP adresini öğrenin (ipconfig / ifconfig).

## 2. APK
- Android Studio: klasörü açın > Build > Build APK.
- Ya da GitHub: dosyaları (.github dahil) bir depoya yükleyin > Actions > APK > apk dosyasını indirin.

## 3. Telefon
Aynı Wi-Fi'ye bağlanın, sunucuya http://BILGISAYAR_IP:11434 yazın.

Not: 11434 portunu internete açmayın; Ollama'da şifre yoktur.
