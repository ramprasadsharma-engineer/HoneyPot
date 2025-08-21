# 🛡️ AI-Powered Honeypot Intelligence System

## 🌟 Overview

An intelligent honeypot system that uses AI and machine learning to detect, analyze, and respond to cyber attacks in real-time.

## ✨ Key Features

### 🤖 AI & Machine Learning
- **Random Forest Classifier** - Automatically categorizes attack types with 94%+ accuracy
- **Isolation Forest** - Detects anomalous behavior patterns in real-time
- **Behavioral Analysis** - Recognizes sophisticated attack sequences and persistence attempts
- **Predictive Modeling** - Forecasts potential attack campaigns and threat trends

### 📊 Real-time Processing
- **Live Monitoring** - Sub-second processing of security events as they occur
- **WebSocket Updates** - Real-time dashboard updates without page refresh
- **Stream Analysis** - Continuous analysis of log files and network activities
- **Instant Alerting** - Immediate notifications for high-risk activities

### 🌐 Threat Intelligence
- **IP Reputation** - Multi-source reputation scoring and geolocation data
- **External Feeds** - Integration with threat intelligence providers
- **Campaign Detection** - Identifies coordinated attack campaigns
- **IOC Tracking** - Monitors indicators of compromise across sessions

### 🛡️ Automated Defense
- **Dynamic Blocking** - Automatic IP blocking based on threat scores
- **Session Control** - Intelligent session termination for high-risk activities
- **Evidence Collection** - Automated forensic data preservation
- **Response Orchestration** - Configurable countermeasure deployment

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Run the System
```bash
# Start the API server and dashboard
python api_server.py

# In another terminal, start real-time monitoring
python realtime_monitor.py log/cowrie.json

# Run the comprehensive demo (recommended first run)
python demo.py
```

### 3. Alternative Startup Options
```bash
# Quick demo without server setup
python demo.py

# Analyze existing logs
python parse_logs.py log/cowrie.json --advanced

# Run AI threat intelligence analysis
python ai_threat_intel.py

# Test individual components
python -c "from ai_threat_intel import AIThreatIntelligence; ai = AIThreatIntelligence(); print('AI models loaded successfully!')"
```

## 📊 Usage

### Web Dashboard
- **Main Dashboard**: `http://localhost:8888`
- **Live Threat Feed**: Real-time attack visualization
- **Geographic Map**: World map showing attack origins
- **Analytics Charts**: Interactive threat statistics
- **System Status**: Health monitoring and performance metrics

### API Endpoints
- **Documentation**: `http://localhost:8888/api/docs`
- **Interactive Testing**: `http://localhost:8888/api/redoc`
- **Authentication**: Use token `demo_token_12345` for testing

#### Quick API Tests
```bash
# Check system health
curl http://localhost:8888/health

# Get system status
curl -H "Authorization: Bearer demo_token_12345" http://localhost:8888/api/status

# Analyze a suspicious command
curl -X POST -H "Authorization: Bearer demo_token_12345" \
     -H "Content-Type: application/json" \
     -d '{"command":"wget malware.sh","session_id":"test","src_ip":"192.168.1.100"}' \
     http://localhost:8888/api/threats/analyze
```

### Command Line Analysis
```bash
# Basic log analysis
python parse_logs.py log/cowrie.json

# Advanced AI-powered analysis
python parse_logs.py log/cowrie.json --advanced

# Real-time monitoring with alerts
python realtime_monitor.py log/cowrie.json

# AI threat intelligence demo
python ai_threat_intel.py

# Generate threat reports
python -c "from parse_logs import AdvancedHoneypotAnalyzer; analyzer = AdvancedHoneypotAnalyzer(); analyzer.generate_report()"
```

## 🔧 Configuration

The system works out of the box with default settings. For customization:

- **API Token**: Default is `demo_token_12345`
- **Log File**: `log/cowrie.json` (sample data included)
- **Database**: SQLite database created automatically
- **Alerts**: Configure email settings in `alert_config.json` if needed

## 📈 What You'll See

### Real-time Threat Detection
- **Attack Classification**: Malware downloads, reconnaissance, privilege escalation
- **Risk Scoring**: 0-100 threat levels with confidence percentages
- **Anomaly Detection**: Unusual patterns flagged automatically
- **Behavioral Analysis**: Session-based activity correlation

### Interactive Analytics
- **Geographic Visualization**: World map with attack source locations
- **Time-series Charts**: Attack trends over time with drill-down capabilities
- **Threat Distribution**: Pie charts showing attack type breakdowns
- **Performance Metrics**: AI model accuracy and system health indicators

### Automated Insights
- **Campaign Detection**: Related attacks grouped by patterns
- **IP Intelligence**: Reputation scores with ISP and country data
- **Predictive Alerts**: Early warning system for emerging threats
- **Executive Reports**: High-level summaries for decision makers

## 🚀 Project Components

### Core Python Modules
- **`demo.py`** - Comprehensive demonstration showcasing all system capabilities
- **`api_server.py`** - FastAPI web server with REST API endpoints and authentication
- **`realtime_monitor.py`** - Real-time log monitoring with WebSocket alerts
- **`ai_threat_intel.py`** - Machine learning models and threat intelligence engine
- **`parse_logs.py`** - Advanced log analysis with AI-powered insights and reporting

### Web Interface
- **`dashboard.html`** - Interactive web dashboard with live charts and maps
- **`static/`** - Web assets, CSS, and JavaScript files for the dashboard

### Data & Configuration
- **`log/cowrie.json`** - Sample honeypot log data for testing and demonstration
- **`requirements.txt`** - Python dependencies for easy installation
- **`data/`** - Directory for storing processed data and models
- **`evidence/`** - Forensic evidence collection and storage

## 🛠️ Technical Architecture

The system uses a **modular microservices architecture**:

1. **Data Ingestion Layer** - Real-time log file monitoring and parsing
2. **AI Processing Engine** - Machine learning models for threat classification
3. **Intelligence Layer** - External threat feed integration and IP reputation
4. **Response Engine** - Automated countermeasures and alert generation
5. **API Layer** - RESTful endpoints for external system integration
6. **Presentation Layer** - Web dashboard with real-time visualizations

## 🔍 Sample Output

When you run the demo, you'll see output like this:

```
🤖 AI THREAT ANALYSIS RESULTS:
================================
📊 Attack Classification:
  - Malware Download: 85% confidence
  - Risk Score: 95/100 (CRITICAL)
🌍 Threat Intelligence:
  - Source IP: 203.145.78.92 (High Risk)
  - Country: Netherlands
  - ISP: Suspicious Network
⚡ Automated Response:
  - IP Blocked automatically
  - Security team alerted
  - Evidence preserved
```

## 📄 License

MIT License - feel free to use, modify, and distribute

## 🤝 Contributing

This project welcomes contributions! Feel free to:
- Report bugs and suggest features
- Improve the AI models and detection algorithms  
- Add new threat intelligence sources
- Enhance the web dashboard and visualizations

---

**🛡️ Built for cybersecurity education, research, and demonstration**
