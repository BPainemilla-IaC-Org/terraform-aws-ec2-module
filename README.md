## Módulo EC2: `terraform-aws-ec2-module`
Ubicación del archivo: Raíz del repositorio del módulo EC2.

```markdown
# 💻 AWS Compute Module (EC2)

Este módulo encapsula el ciclo de vida y aprovisionamiento de instancias de cómputo elástico de Amazon EC2, automatizando la
inyección de llaves SSH criptográficas y el arranque de servicios web básicos.

## 🗺️ Diagrama de Componente de Cómputo

               [ Llave Privada Local (.pem) ]
                            │ (Autenticación SSH)
                            ▼
┌──────────────────────────────────────────────────────────┐
│ Instancia Amazon EC2                                     │
│                                                          │
│  ┌────────────────────┐      ┌────────────────────────┐  │
│  │  Ubuntu Server OS  │ ────►│ User Data: Script Bash │  │
│  └────────────────────┘      │ (Instala Apache Web)   │  │
│                              └────────────────────────┘  │
└──────────────────────────────────────────────────────────┘

🚀 Características del Módulo
Generación Dinámica de Llaves: Utiliza el proveedor de llaves TLS nativo de Terraform para crear un par de claves asimétricas
RSA de alta entropía.

Persistencia de Llave Privada: Vuelca la llave privada directamente en el entorno de desarrollo como archivo .pem mediante
un recurso de archivo local.

Filtrado Dinámico de AMIs: Implementa bloques data para consultar y seleccionar de manera automatizada la última imagen oficial
disponible de Ubuntu Server.

Aprovisionamiento Automático: Utiliza la directriz user_data para inyectar scripts en la fase de inicialización (bootstrap),
instalando y activando servicios como el servidor web Apache de forma nativa.


🛠️ Variables de Entrada (Inputs)
┌─────────────────────────────────────────────────────────────────────────────────────────────────────┐
|  Nombre            |          Descripción                          |     Tipo     |    Defecto      |
|─────────────────────────────────────────────────────────────────────────────────────────────────────|
|  ec2_instance_type | Tamaño y tipo de instancia (ej. t2.micro)     |    string    |   "t2.micro"    |
|─────────────────────────────────────────────────────────────────────────────────────────────────────|
|  ec2_instance_name | Nombre o tag asignado al recurso en AWS       |    string    |     N/A         |
|─────────────────────────────────────────────────────────────────────────────────────────────────────|
|  subnet_id         | ID de la subred donde se desplegará el host   |    string    |     N/A         |
|─────────────────────────────────────────────────────────────────────────────────────────────────────|
|  ssh_key_name      | Nombre para registrar la llave pública en AWS |    string    |     N/A         |
└─────────────────────────────────────────────────────────────────────────────────────────────────────┘

📤 Variables de Salida (Outputs)
┌────────────────────────────────────────────────────────────────────────────────────────┐
|  Nombre              |                 Descripción                                     |
|────────────────────────────────────────────────────────────────────────────────────────|
|  instance_id         | Identificador único de la VPC creada en AWS.                    |
|────────────────────────────────────────────────────────────────────────────────────────|
|  instance_ip         | Dirección IP pública asignada dinámicamente al host.            |
└────────────────────────────────────────────────────────────────────────────────────────┘
