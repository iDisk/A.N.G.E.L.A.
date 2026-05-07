# ANGELA - Auditoría Forense de Exposición de Identidades

**ANGELA** es una plataforma web profesional de auditoría y forense para detectar exposición de datos personales, mal uso de identidad y campañas publicitarias dirigidas no autorizadas.

## ⚖️ Propósito Legal
- Auditoría de seguridad de datos con **consentimiento informado**
- Cumplimiento normativo y compliance
- Detección de errores en gestión de información personal
- Recomendaciones legales basadas en IA
- Investigación forense autorizada

## 🏗️ Arquitectura

```
ANGELA/
├── backend/              # FastAPI + Python
│   ├── app/
│   │   ├── core/        # Seguridad, config, BD
│   │   ├── modules/     # Motores de búsqueda
│   │   ├── models/      # Modelos SQLAlchemy
│   │   └── schemas/     # Validación Pydantic
│   ├── main.py
│   └── requirements.txt
├── frontend/            # Interfaz web segura
├── docs/               # Documentación legal y técnica
└── config/             # Configuración
```

## 🔍 Módulos de Búsqueda

1. **Search Engines** - Google, Bing, DuckDuckGo
2. **Social Media** - Twitter, Instagram, LinkedIn, Facebook
3. **Exposed Databases** - Have I Been Pwned, Leak-Lookup
4. **Public Records** - Registros públicos, dominios WHOIS
5. **Ad Networks** - Meta, Google Ads, Programmatic

## 🤖 Motor IA Legal

Análisis automático de hallazgos y recomendaciones:
- Cumplimiento GDPR/CCPA/LSRPD
- Acciones recomendadas
- Rutas de reclamación legal
- Plantillas de notificación

## 🔐 Seguridad

- ✅ Autenticación JWT
- ✅ Encriptación de datos sensibles
- ✅ Auditoría completa de operaciones
- ✅ Control de acceso basado en roles (RBAC)
- ✅ Cumplimiento de protección de datos

## 📋 Requisitos

- Python 3.10+
- PostgreSQL
- Redis (caché)
- Node.js (frontend)

---

**Uso responsable**: Esta herramienta solo debe utilizarse con consentimiento y autorización legal.
