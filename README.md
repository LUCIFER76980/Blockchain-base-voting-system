# Blockchain-Based Voting System

A decentralized voting application built with Django (Python) for the frontend and Solidity smart contracts on the Ethereum blockchain. This system provides a transparent, tamper-proof voting mechanism using blockchain technology.

## 🏗️ Architecture

- **Frontend**: Django 5.0 (Python web framework)
- **Backend**: Solidity Smart Contracts (Ethereum)
- **Blockchain Network**: Ganache (local blockchain for development)
- **Web3 Integration**: web3.py library

## 📋 Features

- **Admin Dashboard**: Manage elections, add candidates, register voters
- **Voter Registration**: Register voters on the blockchain
- **Candidate Management**: Add political parties/candidates
- **Voting**: Secure blockchain-based voting
- **Results**: Real-time vote counting and winner determination
- **Election Control**: Start and end elections

## 🛠️ Prerequisites

Before running this project, ensure you have the following installed:

- Python 3.8+
- Node.js and npm
- Ganache (Ethereum blockchain for local development)
- Git

## 📥 Installation

### 1. Clone the Repository

```
bash
git clone <repository-url>
cd Blockchain-Based-Voting-System
```

### 2. Create Virtual Environment

```
bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Python Dependencies

```
bash
pip install django web3
```

### 4. Install and Configure Ganache

1. Download Ganache from [https://www.trufflesuite.com/ganache](https://www.trufflesuite.com/ganache)
2. Launch Ganache and create a new workspace
3. Note the RPC Server URL (default: `http://127.0.0.1:7545`)
4. Note one of the account addresses and its private key

### 5. Deploy the Smart Contract

1. Open Remix IDE (https://remix.ethereum.org)
2. Create a new file named `votingg.sol` and paste the contract code
3. Compile the contract (Solidity version 0.8.19)
4. Deploy to Ganache network
5. Copy the deployed contract address and update it in `voting/views.py`

```
python
# In voting/views.py, update this line:
contract_address = "YOUR_DEPLOYED_CONTRACT_ADDRESS"
```

### 6. Configure Django

```
bash
# Run migrations
python manage.py migrate

# Create superuser (optional)
python manage.py createsuperuser
```

## 🚀 How to Run

### Step 1: Start Ganache

Ensure Ganache is running and connected to `http://127.0.0.1:7545`

### Step 2: Run Django Server

```
bash
python manage.py runserver
```

### Step 3: Access the Application

Open your browser and navigate to:
- **Homepage**: http://127.0.0.1:8000/
- **Admin Login**: http://127.0.0.1:8000/admin/
- **Results**: http://127.0.0.1:8000/result/

## 📖 Usage Guide

### Admin Workflow

1. Navigate to `/admin/` and login with the election official's private key
2. Go to Admin Dashboard
3. **Register Voters**: Add voter addresses and names
4. **Add Candidates**: Add political parties/candidates
5. **Start Election**: Begin the voting period
6. **End Election**: Close voting and view results

### Voting Workflow

1. Voters access the system via `/user/`
2. Connect with their Ethereum wallet address
3. Cast their vote (one vote per registered voter)
4. Results are calculated automatically after election ends

## 📁 Project Structure

```
Blockchain-Based-Voting-System/
├── votingg.sol              # Solidity smart contract
├── manage.py               # Django management script
├── README.md                # This file
├── voting/                  # Django voting app
│   ├── views.py            # View functions
│   ├── models.py           # Database models
│   ├── forms.py            # Django forms
│   ├── urls.py             # URL routing
│   ├── contract/           # Contract utilities
│   └── templates/          # HTML templates
├── voting_system/           # Django project settings
│   ├── settings.py         # Project configuration
│   ├── urls.py             # Main URL routing
│   └── wsgi.py             # WSGI configuration
└── db.sqlite3              # SQLite database
```

## 🔧 Smart Contract Functions

| Function | Description |
|----------|-------------|
| `registerVoter()` | Register a new voter |
| `addCandidates()` | Add a candidate/party |
| `startElection()` | Begin the voting period |
| `vote()` | Cast a vote |
| `endElection()` | End the voting period |
| `getWinner()` | Get the winning candidate |

## ⚠️ Important Notes

1. **Development Only**: This project uses Ganache for local blockchain development
2. **Private Keys**: Never share your private keys
3. **Contract Address**: Update the contract address in `views.py` after deployment
4. **Chain ID**: The project uses chain ID 1337 (Ganache default)

## 🐛 Troubleshooting

### Issue: Connection Error
- Ensure Ganache is running
- Check the RPC URL in `views.py`

### Issue: Transaction Failed
- Verify you're using the correct account with sufficient ETH
- Check gas settings in the contract interaction

### Issue: Contract Not Found
- Verify the contract address in `views.py`
- Ensure the contract is deployed to the correct network

## 📄 License

This project is for educational purposes.

## 👨‍💻 Author

Developed as a blockchain-based voting system demonstration.
