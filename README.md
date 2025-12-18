# 🏥 Hospital Enterprise EHR System

A modern, full-featured Electronic Health Record (EHR) system built with React. This application provides comprehensive patient care management with role-based access control for healthcare professionals.

![EHR System](https://img.shields.io/badge/Status-Active-success)
![License](https://img.shields.io/badge/License-MIT-blue)
![React](https://img.shields.io/badge/React-18-61dafb)

## ✨ Features

### 🎯 Core Functionality
- **Multi-Role Support**: Physician, Nurse, Admin, Pharmacist, Lab Tech, Radiology
- **Patient Management**: Complete patient registration and demographic tracking
- **Clinical Documentation**: Progress notes, H&P, discharge summaries
- **Medication Management**: MAR (Medication Administration Record) with full prescribing
- **Laboratory Results**: Complete lab ordering and result tracking
- **Order Management**: CPOE (Computerized Provider Order Entry)
- **Vital Signs**: Comprehensive vital sign monitoring and trending
- **Real-time Clock**: Live timestamp for all clinical documentation

### 🎨 Modern UI/UX
- Beautiful gradient design with purple-violet theme
- Smooth animations and transitions
- Responsive layout for all devices
- Interactive hover effects
- Professional modal dialogs
- Toast notifications
- Empty state illustrations

### 🔐 Role-Based Access
Each role has specific modules tailored to their workflow:
- **Physician**: Summary, H&P, Progress, Orders, Labs, Imaging, Procedures, Discharge
- **Nurse**: Summary, MAR, Vitals, I&O, Assessment, Orders, Labs
- **Admin**: Summary, Registration, Billing, Insurance, Reports, Scheduling
- **Pharmacist**: Summary, MAR, Orders, Verification, Drug Info
- **Lab Tech**: Summary, Labs, Orders, Results, Quality
- **Radiology**: Summary, Imaging, Orders, PACS, Reports

## 🚀 Quick Start

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/medical-ehr-system.git
cd medical-ehr-system
```

2. **Open the application**
```bash
# Simply open index.html in your browser
open index.html

# Or use a local server
python -m http.server 8000
# Then navigate to http://localhost:8000
```

### No Build Required!
This is a standalone HTML application that runs entirely in the browser. No npm, webpack, or build process needed!

## 📖 Usage Guide

### Getting Started

1. **Login**
   - Select your role (Physician, Nurse, Admin, etc.)
   - Enter any username and password
   - Click "Sign In"

2. **Add Your First Patient**
   - Navigate to the "Summary" module (default landing page)
   - Click "➕ Add Patient"
   - Fill in required fields:
     - Patient Name *
     - MRN (Medical Record Number) *
     - Age *
     - Gender (optional)
     - Admit Date (optional)
     - Diagnosis (optional)
   - Click "Add Patient"

3. **Enter Clinical Data**
   - Select a patient from the Summary page
   - Navigate to different modules using the sidebar
   - Use the "➕" buttons to add:
     - Lab results
     - Medications
     - Vital signs
     - Orders
     - Progress notes

### Module-Specific Features

#### 📊 Labs Module
- Add lab tests with results
- Track test values and normal ranges
- View ordered by provider and timestamp

#### 💊 MAR (Medication Administration Record)
- Add medications with dose, route, frequency
- Track medication orders
- Document prescribing provider

#### ❤️ Vitals Module
- Record vital signs (BP, HR, Temp, RR, SpO2)
- Track trends over time
- Document who recorded the vitals

#### 📋 Orders Module
- Place orders by type (Lab, Imaging, Medication, etc.)
- Set priority levels (Routine, Urgent, STAT)
- Track order status and timestamps

#### 📝 Progress Notes
- Create clinical documentation
- Multiple note types (Progress, Admission, Discharge, etc.)
- Automatic timestamps and author attribution

## 🛠️ Technology Stack

- **React 18**: UI framework
- **Babel Standalone**: JSX transformation in browser
- **CSS3**: Modern styling with gradients and animations
- **Google Fonts**: Inter & Poppins for typography
- **LocalStorage Ready**: Easy to add data persistence

## 🎨 Customization

### Color Scheme
The application uses CSS custom properties for easy theming. Edit the `:root` section in the `<style>` tag:

```css
:root {
    --primary: #0066FF;
    --success: #00C853;
    --danger: #FF1744;
    --warning: #FFC400;
    /* ... more colors */
}
```

### Adding New Modules
1. Add module to appropriate role in `ROLES` object
2. Create module UI in the main content area
3. Add navigation link in sidebar

### Data Persistence
Currently, data resets on page refresh. To add persistence:

```javascript
// Save data
localStorage.setItem('patients', JSON.stringify(patients));

// Load data
const savedPatients = JSON.parse(localStorage.getItem('patients') || '[]');
```

## 📱 Screenshots

### Login Screen
Beautiful gradient login with role selection

### Dashboard
Clean, modern interface with stats and patient management

### Clinical Modules
Comprehensive data entry forms with validation

## 🔒 Security Considerations

**⚠️ IMPORTANT**: This is a demonstration/prototype application and should NOT be used for actual patient care without proper security implementation:

- No authentication backend
- No data encryption
- No HIPAA compliance measures
- No audit logging
- Client-side only (data not persisted)

### For Production Use, Implement:
- Secure authentication (OAuth, JWT)
- HTTPS/TLS encryption
- Role-based access control (RBAC) backend
- Database with encryption at rest
- Audit trails for all actions
- HIPAA compliance measures
- Regular security audits

## 📋 Future Enhancements

- [ ] Backend API integration
- [ ] Database persistence
- [ ] User authentication system
- [ ] Advanced charting and analytics
- [ ] Document uploads (PDFs, images)
- [ ] E-prescribing integration
- [ ] HL7/FHIR compatibility
- [ ] Reporting and analytics dashboard
- [ ] Mobile app version
- [ ] Dark mode theme
- [ ] Multi-language support
- [ ] Print functionality
- [ ] Advanced search and filtering

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍⚕️ Author

**DD**
- Economics @ The City College of New York
- Applied Behavior Analysis @ Hunter College

## 🙏 Acknowledgments

- Healthcare professionals who provided workflow insights
- Open source community for React and related tools
- Modern UI/UX design principles from healthcare applications

## 📞 Support

For questions or support, please open an issue on GitHub.

---

**Disclaimer**: This software is for educational and demonstration purposes only. It is not intended for use in actual clinical settings without proper security implementation, regulatory compliance, and medical device certification.

## 🎯 Project Status

Currently in **active development**. This is a prototype/demonstration version showcasing modern healthcare UI/UX patterns and workflows.

**Version**: 1.0.0  
**Last Updated**: December 2024

---

Made with ❤️ for better healthcare technology
