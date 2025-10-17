# 🧾 API de Vendas - Django REST Framework

Projeto de API RESTful para gestão de vendas, desenvolvido com **Python** e **Django REST Framework**.

## 🚀 Funcionalidades
- Cadastro de clientes 👥  
- Cadastro de produtos 📦  
- Registro de vendas com itens e cálculo automático de subtotais 💳  
- Endpoints RESTful prontos para integração com frontend ou mobile

## 💻 Tecnologias
- Python  
- Django  
- Django REST Framework  
- SQLite / PostgreSQL  

## ⚙️ Como executar
```bash
git clone https://github.com/SEU_USUARIO/api-vendas-django-drf.git
cd api-vendas-django-drf
python -m venv venv
source venv/bin/activate  # ou venv\Scripts\activate no Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
