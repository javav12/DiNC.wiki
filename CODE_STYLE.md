# Code Style Guide - Kod Stil Rehberi

## 📝 Yorumlar / Comments

### Dual Language (İki Dil)
Her yorum **İngilizce + Türkçe** yapılmalıdır:

```python
# Good / İyi ✅
def get_cpu_load() -> float:
    """
    Get current CPU load percentage.
    / Mevcut CPU yükü yüzdesini al.
    """
    return psutil.cpu_percent(interval=0.5)

# Bad / Kötü ❌
def get_cpu_load():
    """Get CPU load"""
    return psutil.cpu_percent(interval=0.5)
```

### Docstring Format

```python
"""
Brief description in English.
/ Türkçe kısa açıklama.

Detailed explanation if needed.
/ Gerekirse detaylı açıklama.

Args:
    param1 (type): Description
                 / Açıklama
    param2 (type): Description
                 / Açıklama

Returns:
    type: Description
        / Açıklama
        
Raises:
    ExceptionType: Description
                 / Açıklama
"""
```

### Inline Comments

```python
# English comment / Türkçe yorum
code_here()

# Multi-line comment
# Multi-satır yorum
code()
```

## 🏗️ Modüler Yapı

### File Header / Dosya Başlığı

```python
"""
src/utils/my_module.py
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Brief description in English.
/ Türkçe kısa açıklama.

Features / Özellikler:
  • Feature 1 / Özellik 1
  • Feature 2 / Özellik 2

Author: DiNC Team
License: GPL-3.0
"""
```

### Section Headers / Bölüm Başlıkları

```python
# ============================================================================
# SECTION NAME / BÖLÜM ADI
# ============================================================================

# Subsection / Alt Bölüm
# / Turkish comment


class MyClass:
    """Class description / Sınıf açıklaması."""
```

## 📋 Dosya Yapısı

```
src/
├── my_module.py
│   ├── Module header
│   ├── Imports
│   ├── Logger setup
│   ├── Constants / Global variables
│   ├── Classes
│   │   ├── Class header
│   │   ├── __init__
│   │   ├── Public methods
│   │   └── Private methods
│   └── Utility functions
└── __init__.py
```

## 🔤 Naming Convention / Adlandırma Kuralı

```python
# Constants / Sabitler
MAX_RETRIES = 3
DEFAULT_TIMEOUT = 5

# Functions / Fonksiyonlar
def get_peer_load():
    pass

def record_success():
    pass

# Classes / Sınıflar
class PeerDiscovery:
    pass

class RegistryMonitor:
    pass

# Private / Özel
def _internal_method():
    pass

def __dunder_method__():
    pass
```

## ✅ Type Hints / Tip İpuçları

```python
from typing import List, Dict, Optional, Callable, Tuple

def fetch_peers(timeout: int = 5) -> List[str]:
    """Get peer addresses / Peer adreslerini al."""
    pass

def handle_callback(fn: Optional[Callable[[bool], None]] = None) -> Dict:
    """Handle with optional callback / İsteğe bağlı callback ile işle."""
    pass

def get_metrics() -> Tuple[float, float]:
    """Return (load, latency) / (yük, gecikme) döndür."""
    pass
```

## 🎯 Example: Well-Formatted Module / İyi Formatlanmış Modül Örneği

```python
"""
src/utils/example.py
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Example well-formatted module.
/ İyi formatlanmış modül örneği.

Author: DiNC Team
License: GPL-3.0
"""

import logging
from typing import Optional, Callable

logger = logging.getLogger(__name__)

# Constants / Sabitler
DEFAULT_TIMEOUT = 5
MAX_RETRIES = 3


class ExampleClass:
    """
    Example class with proper documentation.
    / Uygun belgelerme ile örnek sınıf.
    
    Attributes:
        name (str): Instance name / Örnek adı
        timeout (int): Request timeout / İstek zaman aşımı
    """
    
    def __init__(self, name: str, timeout: int = DEFAULT_TIMEOUT):
        """
        Initialize example class.
        / Örnek sınıfı başlat.
        
        Args:
            name: Instance identifier
                / Örnek tanımlayıcı
            timeout: Timeout in seconds
                   / Saniye cinsinden zaman aşımı
        """
        self.name = name
        self.timeout = timeout
        logger.info(f"✓ {self.name} initialized / Başlatıldı")
    
    def do_something(self, param: str) -> bool:
        """
        Perform an action.
        / Bir işlem gerçekleştir.
        
        Args:
            param: Parameter description
                 / Parametre açıklaması
        
        Returns:
            True if successful / Başarılı ise True
        
        Raises:
            ValueError: If param is empty
                      / param boşsa ValueError
        """
        if not param:
            raise ValueError("param cannot be empty / param boş olamaz")
        
        logger.debug(f"Executing {self.name}.do_something('{param}')")
        
        # Business logic / İş mantığı
        result = len(param) > 0
        
        return result
    
    def _internal_method(self) -> None:
        """
        Internal method for private use.
        / Özel kullanım için iç method.
        """
        logger.debug(f"Internal method called / İç method çağrıldı")


# ============================================================================
# UTILITY FUNCTIONS / YARDIMCI FONKSİYONLAR
# ============================================================================

def helper_function(data: list) -> int:
    """
    Helper function description.
    / Yardımcı fonksiyon açıklaması.
    
    Args:
        data: Input list / Giriş listesi
    
    Returns:
        Processed count / İşlenen sayı
    """
    return len(data)
```

## 📋 Checklist / Kontrol Listesi

- [ ] Docstring (İngilizce + Türkçe)
- [ ] Type hints (tip ipuçları)
- [ ] Inline comments (satır içi yorumlar)
- [ ] Modular functions (modüler fonksiyonlar)
- [ ] Error handling (hata işlemesi)
- [ ] Logger calls (logger çağrıları)
- [ ] Constants use (sabitler kullanılıyor)

---

**Kod kalitesi = Okunabilirlik + Bakımlanabilirlik** 🎯
