# 🚲 Bike Rental CLI System

A command-line bike rental management system built with Bash scripts and PostgreSQL. This tool allows shop employees to manage bicycle rentals, returns, and customer registration through a simple terminal interface.

## 📋 Features

- **Rental Management**: Rent available bicycles to customers
- **Customer Registration**: Automatically register new customers during rental
- **Return Processing**: Handle bicycle returns with rental history tracking
- **Database Persistence**: All operations stored in PostgreSQL with complete audit trail
- **Simple Menu Interface**: Intuitive numbered menu system

## 🗄️ Database Schema

The system uses three main tables:

- **bikes**: Available bicycles with type, size, and availability status
- **customers**: Registered customers with contact information
- **rentals**: Complete rental history with timestamps

## 🚀 Quick Start

### Prerequisites
- PostgreSQL installed and running
- `psql` command-line tool
- Bash shell

## Execution
./bike-shop.sh

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/KodeDev/bike-rental-bash-sql
.git

# Connect to PostgreSQL and create the database structure
psql --username=freecodecamp --dbname=bikes -f bike-shop.sql
