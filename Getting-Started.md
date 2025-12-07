# Getting Started - DiNC

## ⚡ 5 Dakikada Başla

### 1. Gereksinimler

```bash
# Python 3.9+
python3 --version

# Go 1.21+
go version

# Bağımlılıkları yükle
pip install -r requirements.txt
go mod download
```

### 2. Registry'i Başlat (Terminal 1)

```bash
go run src/registry_server/main.go
```

Çıktı:
```
Registry çalışıyor: http://localhost:8000
```

### 3. Node'ları Başlat (Terminal 2 & 3)

```bash
# Node 1
python3 src/node_server.py --port 8081

# Node 2
python3 src/node_server.py --port 8082
```

### 4. Test Et (Terminal 4)

```bash
# Health check
curl http://localhost:8081/health

# Load endpoint
curl http://localhost:8081/load

# Botlist (A_M_R mode'da)
curl http://localhost:8081/a_m_r/botlist
```

## 🧪 Load Test

```bash
# Async mode (önerilen)
python3 src/load_test.py --mode async --rate 50

# Thread mode
python3 src/load_test.py --mode thread --rate 50
```

## 📊 Web UI

```
http://localhost:8081  - Node 1 status
http://localhost:8082  - Node 2 status
```

## ⚙️ Konfigürasyon

### CPU Eşiğini Değiştir

```bash
python3 src/node_server.py --port 8081 --cpu-threshold 80.0
```

### Load Test Hızını Değiştir

```bash
python3 src/load_test.py --mode async --rate 100 --concurrent 200
```

## 🆘 Sorun Giderme

### Registry'ye bağlanamıyorum

```bash
# Registry çalışıyor mu?
curl http://localhost:8000/health

# Port açık mı?
lsof -i :8000
```

### Sonsuz redirect döngüsü

```bash
# Headers'ı kontrol et
curl -v http://localhost:8081/

# X-Redirect-Count'u gözle
```

## 📖 Sonraki Adımlar

- [API Reference](API-Reference) - Tüm endpoint'leri öğren
- [A_M_R](A-M-R) - P2P fallback sistemini anla
- [SSL Setup](SSL-SETUP) - HTTPS'i kur

---

**Daha fazla yardım mı gerekli?** → [GitHub Issues](https://github.com/javav12/DiNC/issues)
