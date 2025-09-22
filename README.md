# 📦 Armazenamento – Revisão (AZ-900)

Este resumo aborda os principais conceitos de **armazenamento no Microsoft Azure**, incluindo serviços, opções de migração, camadas e tipos de contas.  

---

## 🔹 Comparação dos Serviços de Armazenamento do Azure
- **Blob Storage** → Armazenamento de objetos não estruturados (imagens, vídeos, backups).  
- **File Storage** → Compartilhamento de arquivos via SMB/NFS.  
- **Queue Storage** → Filas para mensagens assíncronas entre aplicações.  
- **Table Storage** → Banco NoSQL de chave/atributo.  
- **Disk Storage** → Discos para máquinas virtuais.  

---

## 🔹 Opções de Migração
- **Azure Migrate** → Avaliação, planejamento e migração de cargas de trabalho para o Azure.  
- **Azure Data Box** → Dispositivo físico seguro para transferir grandes volumes de dados para a nuvem.  

---

## 🔹 Camadas de Armazenamento
- **Hot** → Acesso frequente, custo de armazenamento maior.  
- **Cool** → Acesso infrequente, custo mais baixo.  
- **Archive** → Dados raramente acessados, custo mínimo de armazenamento, maior latência de recuperação.  

---

## 🔹 Opções de Redundância
- **LRS (Locally Redundant Storage)** → Cópias dentro de um único datacenter.  
- **ZRS (Zone Redundant Storage)** → Replicação em diferentes zonas da mesma região.  
- **GRS (Geo-Redundant Storage)** → Replicação entre regiões geográficas.  
- **RA-GRS (Read-Access GRS)** → Igual ao GRS, mas com acesso de leitura na região secundária.  

---

## 🔹 Contas e Tipos de Armazenamento
- **General Purpose v2 (GPv2)** → Conta mais usada, suporta blobs, arquivos, filas e tabelas.  
- **Block Blob Storage** → Armazenamento otimizado para blobs em grande escala.  
- **Premium Storage** → Discos SSD para alto desempenho.  

---

## 🎯 Conclusão
O **Azure Storage** oferece múltiplas opções para atender diferentes cenários de uso:  
- Flexibilidade em serviços (blobs, arquivos, filas, tabelas, discos).  
- Migração facilitada com **Azure Migrate** e **Data Box**.  
- Escolha entre camadas, redundâncias e tipos de conta conforme custo e necessidade.  
