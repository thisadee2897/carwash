# Requirements Document
## ระบบหยอดเหรียญล้างรถอัตโนมัติ (Automated Car Wash System)

### 1. ภาพรวมโครงการ (Project Overview)

#### 1.1 วัตถุประสงค์หลัก
- พัฒนาระบบหยอดเหรียญล้างรถอัตโนมัติที่สามารถควบคุมผ่านแอปพลิเคชันมือถือ
- ใช้เทคโนโลยี ESP32 สำหรับควบคุมระบบฮาร์ดแวร์
- พัฒนาแอปพลิเคชันด้วย Flutter สำหรับการจัดการและตรวจสอบระบบ
- รองรับการชำระเงินผ่านหลายช่องทาง (เหรียญ, QR Code, บัตรเครดิต)

#### 1.2 ขอบเขตโครงการ
- ระบบควบคุมฮาร์ดแวร์ด้วย ESP32
- แอปพลิเคชันมือถือสำหรับผู้ใช้งาน
- แอปพลิเคชันจัดการสำหรับเจ้าของ/ผู้ดูแลระบบ
- ระบบบันทึกและรายงานการใช้งาน
- ระบบการชำระเงิน

---

### 2. ความต้องการทางธุรกิจ (Business Requirements)

#### 2.1 ผู้มีส่วนได้ส่วนเสีย
- **ลูกค้า**: ผู้ใช้บริการล้างรถ
- **เจ้าของธุรกิจ**: ผู้ลงทุนและจัดการระบบ
- **พนักงานดูแล**: ผู้ดูแลและบำรุงรักษาระบบ
- **ผู้ให้บริการชำระเงิน**: ธนาคาร, บริษัทบัตรเครดิต

#### 2.2 ฟีเจอร์หลักทางธุรกิจ
- รองรับการทำงาน 24/7
- ระบบการชำระเงินหลากหลายรูปแบบ
- การตรวจสอบสถานะเครื่องแบบเรียลไทม์
- ระบบรายงานรายได้และการใช้งาน
- การแจ้งเตือนเมื่อเครื่องมีปัญหา
- ระบบจัดการคิวลูกค้า

---

### 3. ความต้องการด้านฮาร์ดแวร์ (Hardware Requirements)

#### 3.1 ESP32 Module
```
- ESP32-WROOM-32D หรือใหม่กว่า
- RAM: 520KB SRAM
- Flash: 4MB minimum
- WiFi: 802.11 b/g/n
- Bluetooth: v4.2 BR/EDR และ BLE
- GPIO: อย่างน้อย 30 pins
- ADC: 12-bit
- Operating Voltage: 3.3V
- Temperature: -40°C ถึง 85°C
```

#### 3.2 เซ็นเซอร์และอุปกรณ์ควบคุม
```
Required Components:
- เซ็นเซอร์ตรวจจับรถ (Ultrasonic HC-SR04 x2)
- เซ็นเซอร์ความดันน้ำ (Pressure Sensor)
- โซลินอยด์วาล์วควบคุมน้ำ (24V Solenoid Valve x3)
- ปั๊มน้ำแรงดันสูง (High Pressure Water Pump 24V)
- รีเลย์ 24V (Relay Module 8-Channel)
- เซ็นเซอร์ระดับน้ำ (Water Level Sensor)
- หน่วยรับเหรียญ (Coin Acceptor)
- QR Code Scanner Module
- LCD Display 16x2 with I2C
- LED Strip สำหรับสถานะ
- Buzzer สำหรับเสียงแจ้งเตือน
- Temperature Sensor (DS18B20)
- Emergency Stop Button
```

#### 3.3 แหล่งจ่ายไฟ
```
- Primary: 220V AC to 24V DC 10A Switching Power Supply
- Backup: 12V Battery + UPS Module
- ESP32: 3.3V (มาจาก ESP32 onboard regulator)
- Protection: Circuit Breaker, Fuse, Surge Protector
```

#### 3.4 กล่องควบคุมและการป้องกัน
```
- IP65 Waterproof Enclosure
- Ventilation Fan with Filter
- Ground Fault Circuit Interrupter (GFCI)
- Lightning Protection
- Cable Glands และ Strain Relief
```

---

### 4. ความต้องการด้านซอฟต์แวร์ (Software Requirements)

#### 4.1 ESP32 Firmware
```
Programming Language: C++ (Arduino IDE / PlatformIO)
Required Libraries:
- WiFi.h (ESP32 Core)
- BluetoothSerial.h
- ArduinoJson.h
- PubSubClient.h (MQTT)
- OneWire.h
- DallasTemperature.h
- LiquidCrystal_I2C.h
- HTTPClient.h
- SPIFFS.h
- Preferences.h (EEPROM alternative)
```

#### 4.2 Flutter Application
```
Framework: Flutter 3.16+
Language: Dart 3.2+
Platform Support: Android 6.0+, iOS 12.0+

Required Dependencies:
- flutter_bluetooth_serial: ^0.4.0
- provider: ^6.1.1
- shared_preferences: ^2.2.2
- qr_code_scanner: ^1.0.1
- permission_handler: ^11.1.0
- geolocator: ^10.1.0
- google_maps_flutter: ^2.5.0
- charts_flutter: ^0.12.0
- http: ^1.1.0
- intl: ^0.18.1
- image_picker: ^1.0.4
- local_notifications: ^16.3.0
- sqflite: ^2.3.0
```

#### 4.3 Backend Services (Optional)
```
- Database: PostgreSQL หรือ MySQL
- Server: Node.js + Express.js
- Cloud: Firebase หรือ AWS
- Payment Gateway: Stripe, PayPal, PromptPay
- Monitoring: InfluxDB + Grafana
```

---

### 5. สถาปัตยกรรมระบบ (System Architecture)

#### 5.1 การเชื่อมต่อ Hardware
```
ESP32 Pin Configuration:
- GPIO 2: LED Status Indicator
- GPIO 4: Relay Control Channel 1 (Main Water Pump)
- GPIO 5: Relay Control Channel 2 (Soap Pump)
- GPIO 18: Relay Control Channel 3 (Wax Pump)
- GPIO 19: Relay Control Channel 4 (Air Dry)
- GPIO 21: I2C SDA (LCD Display)
- GPIO 22: I2C SCL (LCD Display)
- GPIO 23: Ultrasonic Trigger (Entry Sensor)
- GPIO 25: Ultrasonic Echo (Entry Sensor)
- GPIO 26: Ultrasonic Trigger (Exit Sensor)
- GPIO 27: Ultrasonic Echo (Exit Sensor)
- GPIO 32: Water Pressure Sensor (Analog)
- GPIO 33: Water Level Sensor (Analog)
- GPIO 34: Temperature Sensor (DS18B20)
- GPIO 35: Emergency Stop Button
- GPIO 12: Coin Acceptor Pulse Input
- GPIO 13: QR Scanner Communication
- GPIO 14: Buzzer Control
- GPIO 15: Service LED Strip
```

#### 5.2 Communication Protocol
```
Bluetooth Communication:
- Protocol: Bluetooth Classic SPP (Serial Port Profile)
- Baud Rate: 115200
- Data Format: JSON
- Connection: Point-to-point
- Range: 10-30 meters
- Security: PIN-based pairing

WiFi Communication (Optional):
- Protocol: HTTP/HTTPS, MQTT
- Network: 2.4GHz
- Security: WPA2/WPA3
- Backup connection for remote monitoring
```

---

### 6. ฟังก์ชันระบบ (System Functions)

#### 6.1 ESP32 Core Functions
```cpp
Core Functions Required:

1. Device Management:
   - initializeHardware()
   - checkSystemStatus()
   - emergencyStop()
   - resetSystem()

2. Sensor Management:
   - readCarPresence()
   - readWaterPressure()
   - readWaterLevel()
   - readTemperature()

3. Payment Processing:
   - processCoinPayment()
   - processQRPayment()
   - validatePayment()
   - updateCredit()

4. Wash Cycle Control:
   - startWashCycle(washType)
   - stopWashCycle()
   - pauseWashCycle()
   - resumeWashCycle()

5. Communication:
   - handleBluetoothCommands()
   - sendStatusUpdate()
   - logEvent()
   - syncWithCloud()

6. Safety Functions:
   - checkSafetyConditions()
   - emergencyShutdown()
   - temperatureProtection()
   - waterLevelProtection()
```

#### 6.2 Flutter App Functions

##### 6.2.1 Customer App Features
```dart
1. Authentication & Profile:
   - User registration/login
   - Profile management
   - Payment method setup
   - Usage history

2. Car Wash Services:
   - Select wash type (Basic, Premium, Deluxe)
   - Real-time pricing display
   - Queue management
   - Service customization

3. Payment Integration:
   - QR Code payment
   - Credit/Debit card
   - Digital wallet
   - Coin deposit tracking

4. Service Monitoring:
   - Real-time wash progress
   - Estimated completion time
   - Service quality feedback
   - Issue reporting

5. Location Services:
   - Find nearby car wash stations
   - GPS navigation
   - Station availability
   - Booking system
```

##### 6.2.2 Admin App Features
```dart
1. Dashboard:
   - Revenue analytics
   - Usage statistics
   - Machine status overview
   - Alert notifications

2. Machine Management:
   - Remote control
   - Maintenance scheduling
   - Configuration settings
   - Firmware updates

3. Financial Management:
   - Daily/Monthly reports
   - Payment reconciliation
   - Pricing management
   - Commission tracking

4. User Management:
   - Customer database
   - Support tickets
   - Feedback management
   - Marketing campaigns

5. Maintenance:
   - Preventive maintenance alerts
   - Spare parts inventory
   - Service history
   - Technician assignment
```

---

### 7. ข้อกำหนดเฉพาะ (Specific Requirements)

#### 7.1 Performance Requirements
```
Response Time:
- Bluetooth connection: < 3 seconds
- Payment processing: < 5 seconds
- Wash cycle start: < 2 seconds
- Emergency stop: < 1 second

Throughput:
- Maximum 100 wash cycles per day per machine
- Support 10 concurrent app connections
- Process 50 payments per hour

Reliability:
- System uptime: 99.5%
- MTBF (Mean Time Between Failures): > 720 hours
- MTTR (Mean Time To Repair): < 4 hours
```

#### 7.2 Security Requirements
```
Data Protection:
- Encrypt payment data (AES-256)
- Secure Bluetooth pairing
- User authentication (OAuth 2.0)
- PCI DSS compliance for payment

Access Control:
- Role-based permissions
- Admin authentication
- Session management
- Audit logging

Physical Security:
- Tamper-evident enclosures
- Emergency stop accessibility
- Camera surveillance integration
- Vandalism protection
```

#### 7.3 Environmental Requirements
```
Operating Conditions:
- Temperature: -10°C to 50°C
- Humidity: 0-95% non-condensing
- Water resistance: IP65
- Vibration resistance: 2G
- Chemical resistance: Car wash detergents

Power Requirements:
- Input: 220V AC ±10%
- Frequency: 50/60Hz
- Power consumption: < 5kW peak
- Emergency backup: 30 minutes minimum
```

---

### 8. การพัฒนาและการทดสอบ (Development & Testing)

#### 8.1 Development Environment Setup
```
Required Software:
1. Arduino IDE 2.0+ หรือ PlatformIO
2. Flutter SDK 3.16+
3. Android Studio / VS Code
4. Git version control
5. Firebase Console (optional)

Hardware Testing Setup:
1. ESP32 Development Board
2. Breadboard และ Jumper Wires
3. Multimeter
4. Oscilloscope (for debugging)
5. Power Supply Variable 0-30V
```

#### 8.2 Testing Strategy
```
Unit Testing:
- Individual sensor functions
- Payment processing logic
- Communication protocols
- Safety mechanisms

Integration Testing:
- Hardware-software integration
- Bluetooth communication
- End-to-end wash cycles
- Payment gateway integration

System Testing:
- Full system functionality
- Performance benchmarks
- Stress testing
- Security penetration testing

User Acceptance Testing:
- Customer app usability
- Admin dashboard functionality
- Real-world scenarios
- Accessibility compliance
```

#### 8.3 Quality Assurance
```
Code Quality:
- Static code analysis
- Code coverage > 80%
- Peer code reviews
- Documentation standards

Safety Testing:
- Emergency stop functionality
- Water leak detection
- Electrical safety compliance
- Fire safety protocols

Reliability Testing:
- 24/7 continuous operation
- Power failure recovery
- Network disconnection handling
- Component failure simulation
```

---

### 9. การติดตั้งและการบำรุงรักษา (Installation & Maintenance)

#### 9.1 Installation Requirements
```
Site Preparation:
- Level concrete foundation
- Electrical supply: 220V 50A
- Water supply: 3-5 bar pressure
- Drainage system
- Internet connectivity (WiFi/Ethernet)

Installation Process:
1. Foundation and utility connections
2. Hardware mounting and assembly
3. Electrical connections and testing
4. Software installation and configuration
5. System calibration and testing
6. User training and handover
```

#### 9.2 Maintenance Schedule
```
Daily Checks:
- Visual inspection
- Water pressure check
- Emergency stop test
- Revenue collection

Weekly Maintenance:
- Sensor calibration check
- Filter replacement
- Software backup
- Performance monitoring

Monthly Service:
- Complete system inspection
- Preventive maintenance
- Software updates
- Security audit

Annual Overhaul:
- Component replacement
- Deep cleaning
- Certification renewal
- Performance optimization
```

---

### 10. โครงสร้างโปรเจกต์ (Project Structure)

#### 10.1 Hardware Project Structure
```
carwash-hardware/
├── src/
│   ├── main.cpp              // Main application
│   ├── config.h              // Configuration constants
│   ├── sensors/
│   │   ├── ultrasonic.cpp
│   │   ├── pressure.cpp
│   │   └── temperature.cpp
│   ├── actuators/
│   │   ├── relays.cpp
│   │   ├── pumps.cpp
│   │   └── valves.cpp
│   ├── communication/
│   │   ├── bluetooth.cpp
│   │   ├── wifi.cpp
│   │   └── mqtt.cpp
│   ├── payment/
│   │   ├── coin_acceptor.cpp
│   │   └── qr_scanner.cpp
│   ├── safety/
│   │   ├── emergency_stop.cpp
│   │   └── safety_checks.cpp
│   └── utils/
│       ├── logger.cpp
│       └── helpers.cpp
├── lib/
├── include/
├── test/
├── data/
│   └── config.json
└── platformio.ini
```

#### 10.2 Flutter Project Structure
```
carwash-app/
├── android/
├── ios/
├── lib/
│   ├── main.dart
│   ├── app.dart
│   ├── core/
│   │   ├── constants/
│   │   ├── services/
│   │   ├── utils/
│   │   └── exceptions/
│   ├── features/
│   │   ├── authentication/
│   │   ├── car_wash/
│   │   ├── payment/
│   │   ├── admin/
│   │   └── maintenance/
│   ├── shared/
│   │   ├── widgets/
│   │   ├── models/
│   │   └── providers/
│   └── presentation/
│       ├── screens/
│       ├── widgets/
│       └── themes/
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
├── test/
└── pubspec.yaml
```

---

### 11. Timeline และ Milestones

#### 11.1 Development Phases
```
Phase 1: Hardware Development (4-6 weeks)
- ESP32 basic setup and sensor integration
- Relay control and safety systems
- Bluetooth communication basic
- Basic wash cycle implementation

Phase 2: Software Development (6-8 weeks)
- Flutter app UI/UX design
- Core functionality implementation
- Payment integration
- Database design and implementation

Phase 3: Integration & Testing (4-6 weeks)
- Hardware-software integration
- End-to-end testing
- Performance optimization
- Security implementation

Phase 4: Deployment & Training (2-3 weeks)
- Installation and setup
- User training
- Documentation
- Go-live support
```

#### 11.2 Key Milestones
```
Week 2: ESP32 basic functionality complete
Week 4: Hardware integration 50% complete
Week 6: Flutter app basic UI complete
Week 8: Payment system integration
Week 10: Beta testing begins
Week 12: Security audit complete
Week 14: Production deployment
Week 16: Post-deployment support
```

---

### 12. งบประมาณและต้นทุน (Budget & Cost)

#### 12.1 Hardware Costs (per unit)
```
Core Components:
- ESP32 Module: $15
- Sensors Package: $100
- Relay Control System: $80
- Water Pumps: $200
- Power Supply: $120
- Enclosure & Protection: $150
- Installation Materials: $100
Total Hardware: ~$765

Optional Components:
- QR Scanner: $50
- LCD Display: $25
- LED Indicators: $30
- Camera Module: $40
Total Optional: ~$145
```

#### 12.2 Software Development Costs
```
Development Team:
- Hardware Engineer: 200 hours × $50/hr = $10,000
- Mobile App Developer: 300 hours × $60/hr = $18,000
- Backend Developer: 150 hours × $55/hr = $8,250
- UI/UX Designer: 100 hours × $45/hr = $4,500
- Project Manager: 50 hours × $70/hr = $3,500
Total Development: ~$44,250

Third-party Services:
- Payment Gateway Setup: $500
- Cloud Services (1 year): $1,200
- SSL Certificates: $200
- App Store Publishing: $200
Total Services: ~$2,100
```

#### 12.3 Operational Costs (Annual)
```
Maintenance & Support:
- Regular maintenance: $2,400
- Remote monitoring: $600
- Software updates: $1,200
- Insurance: $800
Total Annual: ~$5,000

Revenue Sharing:
- Payment gateway fees: 2.9% per transaction
- App store fees: 30% of premium features
- Cloud storage: $100/month
```

---

### 13. ความเสี่ยงและการบริหารความเสี่ยง (Risk Management)

#### 13.1 Technical Risks
```
High Risk:
- ESP32 hardware failure
- Bluetooth connectivity issues
- Water damage to electronics
- Power supply failures

Mitigation Strategies:
- Redundant systems design
- Waterproof enclosures IP65+
- UPS backup power
- Remote monitoring alerts
```

#### 13.2 Business Risks
```
Medium Risk:
- Payment gateway downtime
- Competition from similar products
- Regulatory compliance changes
- Customer adoption rate

Mitigation Strategies:
- Multiple payment options
- Unique value propositions
- Regular compliance audits
- Marketing and customer education
```

#### 13.3 Security Risks
```
High Risk:
- Payment data breach
- Unauthorized system access
- Man-in-the-middle attacks
- Physical tampering

Mitigation Strategies:
- End-to-end encryption
- Regular security audits
- Physical security measures
- Incident response plan
```

---

### 14. การสนับสนุนและบำรุงรักษา (Support & Maintenance)

#### 14.1 Support Structure
```
Level 1 Support: Customer Service
- Operating hours: 8 AM - 8 PM
- Response time: < 2 hours
- Channels: Phone, email, in-app chat
- Issues: Basic troubleshooting, usage questions

Level 2 Support: Technical Support
- Operating hours: 24/7 on-call
- Response time: < 1 hour for critical issues
- Remote diagnostic capabilities
- Issues: System failures, technical problems

Level 3 Support: Engineering
- Response time: < 4 hours for critical issues
- On-site support available
- Hardware replacement capabilities
- Issues: Complex technical problems, upgrades
```

#### 14.2 Maintenance Programs
```
Preventive Maintenance:
- Automated self-diagnostics
- Predictive maintenance alerts
- Scheduled component replacement
- Performance optimization

Corrective Maintenance:
- Emergency repair protocols
- Spare parts inventory
- Rapid response team
- Minimal downtime procedures

Evolutionary Maintenance:
- Regular software updates
- Feature enhancements
- Security patches
- Performance improvements
```

---

### 15. การปฏิบัติตามกฎหมายและมาตรฐาน (Compliance & Standards)

#### 15.1 Safety Standards
```
Electrical Safety:
- IEC 61508 (Functional Safety)
- IEC 60204-1 (Electrical Equipment)
- Local electrical codes compliance

Water Safety:
- IP65 ingress protection rating
- GFCI protection
- Leak detection systems

Mechanical Safety:
- Emergency stop requirements
- Safety interlocks
- Warning signs and labels
```

#### 15.2 Communication Standards
```
Wireless Communication:
- FCC Part 15 (US)
- ETSI EN 300 328 (Europe)
- Local spectrum regulations

Data Protection:
- GDPR compliance (if applicable)
- Local privacy laws
- PCI DSS for payment data
```

#### 15.3 Environmental Standards
```
Environmental Compliance:
- RoHS directive compliance
- WEEE directive compliance
- Local environmental regulations

Water Management:
- Water recycling regulations
- Discharge permit requirements
- Chemical usage regulations
```

---

### 16. เอกสารและการฝึกอบรม (Documentation & Training)

#### 16.1 Technical Documentation
```
System Documentation:
- Architecture diagrams
- API documentation
- Database schema
- Network topology

Installation Documentation:
- Site preparation requirements
- Installation procedures
- Configuration guidelines
- Testing procedures

Maintenance Documentation:
- Maintenance schedules
- Troubleshooting guides
- Spare parts catalog
- Service procedures
```

#### 16.2 User Documentation
```
Customer Documentation:
- Quick start guide
- Mobile app user manual
- Payment instructions
- FAQ and troubleshooting

Operator Documentation:
- Daily operations manual
- Admin dashboard guide
- Emergency procedures
- Reporting guidelines
```

#### 16.3 Training Programs
```
End User Training:
- Mobile app usage
- Payment methods
- Safety procedures
- Emergency contacts

Operator Training:
- System operation
- Basic troubleshooting
- Daily maintenance
- Customer service

Technician Training:
- System architecture
- Advanced troubleshooting
- Repair procedures
- Safety protocols
```

---

### 17. การขยายระบบและอนาคต (Scalability & Future)

#### 17.1 Scalability Considerations
```
Horizontal Scaling:
- Multi-location support
- Centralized management
- Load balancing
- Database clustering

Vertical Scaling:
- Hardware upgrades
- Performance optimization
- Feature enhancements
- Capacity improvements
```

#### 17.2 Future Enhancements
```
Phase 2 Features:
- AI-powered wash optimization
- Predictive maintenance
- Customer loyalty programs
- Integration with car dealerships

Phase 3 Features:
- IoT sensor network
- Machine learning analytics
- Automated chemical mixing
- Solar power integration

Long-term Vision:
- Fully autonomous operation
- Subscription-based services
- Fleet management integration
- Smart city connectivity
```

---

### 18. การติดต่อและการสนับสนุน (Contact & Support)

#### 18.1 Project Team Contacts
```
Project Manager: [Name, Phone, Email]
Hardware Engineer: [Name, Phone, Email]
Software Developer: [Name, Phone, Email]
Technical Support: [Phone, Email, Hours]
Emergency Support: [24/7 Phone Number]
```

#### 18.2 Vendor Contacts
```
Hardware Suppliers: [Contact Information]
Software Vendors: [Contact Information]
Payment Gateway: [Support Information]
Cloud Services: [Support Information]
Installation Team: [Contact Information]
```

---

### 19. ภาคผนวก (Appendices)

#### 19.1 Circuit Diagrams
```
[Detailed electrical schematics would be attached]
- Power distribution diagram
- ESP32 connection diagram
- Sensor wiring diagram
- Safety circuit diagram
```

#### 19.2 Code Examples
```
[Sample code snippets would be included]
- ESP32 main program structure
- Flutter app basic setup
- Communication protocol examples
- Safety function implementations
```

#### 19.3 Testing Procedures
```
[Detailed testing procedures would be documented]
- Hardware testing checklist
- Software testing procedures
- Integration testing steps
- User acceptance testing criteria
```

---

### 20. การอนุมัติและการลงนาม (Approval & Signatures)

```
Prepared by: _____________________ Date: _________
[Technical Lead]

Reviewed by: _____________________ Date: _________
[Project Manager]

Approved by: _____________________ Date: _________
[Business Owner]

Technical Review: ________________ Date: _________
[Senior Engineer]

Final Approval: __________________ Date: _________
[Executive Sponsor]
```

---

**Document Version**: 1.0  
**Last Updated**: August 25, 2025  
**Next Review**: September 25, 2025  

**Confidentiality**: This document contains proprietary information and is intended for authorized personnel only.

---

*หมายเหตุ: เอกสารนี้เป็นฉบับร่างและต้องการการปรับปรุงตามความต้องการเฉพาะของโครงการ ควรปรึกษาผู้เชี่ยวชาญด้านวิศวกรรมและกฎหมายที่เกี่ยวข้องก่อนการดำเนินการ*
