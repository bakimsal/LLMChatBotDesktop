# LLM Chatbot Desktop (C# WinForms)

Bu proje, C# ve Windows Forms kullanılarak geliştirilmiş bir masaüstü sohbet uygulamasıdır.
Uygulama, OpenAI LLM (Large Language Model) API kullanarak kullanıcı mesajlarına gerçek zamanlı
yanıt verir.

## Özellikler
- Windows Forms masaüstü arayüz
- OpenAI API entegrasyonu
- Canlı cevap akışı (streaming)
- Model seçimi (ComboBox)
- Enter ile mesaj gönderme, Shift+Enter ile alt satır
- Sohbeti durdurma ve temizleme
- API anahtarı appsettings.json üzerinden güvenli şekilde okunur

## Kullanılan Teknolojiler
- C#
- .NET (WinForms)
- HttpClient
- OpenAI Responses API

## Kurulum
1. Projeyi klonlayın veya indirin
2. `appsettings.json` dosyasına kendi OpenAI API anahtarınızı ekleyin
3. Visual Studio üzerinden projeyi çalıştırın (F5)

```json
{
  "OpenAI": {
    "ApiKey": "sk-API_KEY_BURAYA"
  }
}
