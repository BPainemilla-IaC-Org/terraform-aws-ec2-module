<div align="center">
  <img src="https://img.shields.io/badge/Amazon_AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/Terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform"/>
  <img src="https://img.shields.io/badge/Ubuntu-%23E95420.svg?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu"/>
</div>

<br>

# AWS Compute Module (EC2)

Módulo estructurado para el aprovisionamiento de capacidad de cómputo elástico (Amazon EC2). Este módulo automatiza la creación de instancias, la generación y administración de llaves criptográficas SSH, y la inyección de scripts de inicialización de servicios web.

## Arquitectura de Cómputo

El siguiente diagrama detalla la interacción entre el entorno local, los mecanismos de seguridad perimetral y la instancia aprovisionada.

```mermaid
graph LR
    classDef ec2 fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#232F3E,font-weight:bold;
    classDef security fill:#cb2431,stroke:#ffffff,stroke-width:2px,color:#ffffff;
    classDef file fill:#2088FF,stroke:#ffffff,stroke-width:2px,color:#ffffff;

    Local["Entorno Local"]:::file -.->|Autenticación SSH| Key["Llave Privada (.pem)"]:::security
    Key -.-> Instance
    
    subgraph Infraestructura AWS
        direction TB
        AMI["Data Source: Ubuntu 24.04 AMI"]:::file --> Instance["Instancia Amazon EC2"]:::ec2
        UserData["User Data Script (Apache Web)"]:::file --> Instance
    end
```
## Características de Implementación
Resolución Dinámica de Imágenes (AMI): Utiliza bloques de datos integrados para consultar dinámicamente la última versión disponible de Ubuntu Server.

Criptografía Automatizada: Implementación del proveedor tls de Terraform para generar pares de claves RSA y volcar la llave privada al almacenamiento local del desarrollador de forma segura.

Bootstrapping Automatizado: Aprovisionamiento de servicios de capa de aplicación (Apache2) en tiempo de arranque mediante el uso del parámetro user_data.

# EJEMPLO DE USO 
```
module "compute" {
  source            = "git::[https://github.com/BPainemilla-IaC-Org/terraform-aws-ec2-module.git?ref=v1.0.0](https://github.com/BPainemilla-IaC-Org/terraform-aws-ec2-module.git?ref=v1.0.0)"
  ssh_key_name      = "produccion-key"
  ssh_key_filename  = "produccion-key.pem"
  tls_key_bits      = 4096
  ec2_instance_name = "Servidor-Web-Principal"
  ec2_instance_type = "t2.micro"
  ami_owner         = "099720109477"
  ssh_connect_user  = "ubuntu"
  subnet_id         = module.networking.subnet_public_a_id
}
```
### Variables de Entrada (Inputs)

| Nombre | Descripción | Tipo | Defecto | Obligatorio |
| :--- | :--- | :--- | :--- | :---: |
| `ec2_instance_name` | Identificador de la instancia en la consola de AWS. | `string` | N/A | **Sí** |
| `subnet_id` | Identificador de la subred destino. | `string` | N/A | **Sí** |
| `ssh_key_name` | Identificador para el registro de la llave pública en AWS. | `string` | N/A | **Sí** |
| `ec2_instance_type` | Capacidad de cómputo (Familia de instancia). | `string` | `"t2.micro"` | No |
| `tls_key_bits` | Longitud en bits para el algoritmo criptográfico RSA. | `number` | `4096` | No |

### Variables de Salida (Outputs)

| Nombre | Descripción |
| :--- | :--- |
| `instance_id` | Identificador físico de la instancia generada por AWS. |
| `instance_ip` | Dirección IPv4 Pública asignada a la interfaz principal de la instancia. |
|  instance_ip         | Dirección IP pública asignada dinámicamente al host.            |
```
