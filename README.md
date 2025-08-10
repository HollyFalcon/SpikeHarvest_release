# 🌾 Spike Harvest - Release Notes

## Version 1.0.0 - Initial Release
**Release Date:** January 15, 2025

### 🎉 **What's New**
This is the initial release of **Spike Harvest**, a comprehensive laboratory envelope management system designed for research facilities and agricultural laboratories.

---

## ✨ **Key Features**

### 📊 **Data Management**
- **CSV/Excel Import & Export** - Seamless data integration with existing workflows
- **Configurable Column Mapping** - Adapt to your existing data structure
- **Real-time Data Validation** - Prevent errors before they happen
- **Direct Data Editing** - Edit raw data files within the application (`Ctrl+Shift+E`)

### 🏷️ **Envelope Processing**
- **Barcode Scanning Support** - Quick data retrieval via barcode input
- **UID Tracking** - Section/Row/Column unique identifier system
- **QR Code Generation** - Configurable QR code formats for easy tracking
- **Batch Envelope Printing** - Process multiple envelopes efficiently

### 🖨️ **Print Management**
- **Live Print Preview** - See exactly what will be printed
- **Customizable Layouts** - Adjust font sizes, envelope dimensions, and QR code placement
- **Scanner Mode** - Streamlined workflow for high-volume processing
- **Print History Logging** - Track all printing activities with timestamps

### 📈 **Performance Analytics**
- **Daily Statistics** - Monitor processing efficiency (`Ctrl+Shift+W`)
- **Time Tracking** - Mean time per entry calculations
- **Historical Data** - View processing trends over time
- **Export Reports** - Generate performance summaries

### 🎨 **User Interface**
- **Modern Design** - Clean, intuitive interface with smooth animations
- **Interactive Elements** - Hover effects and visual feedback
- **Background Themes** - Customizable visual appearance
- **Responsive Layout** - Adapts to different screen sizes

### ⚙️ **Advanced Features**
- **Trial Management** - Easy switching between different experiments
- **Settings Persistence** - Your preferences are automatically saved
- **Auto-Update System** - Stay current with the latest features
- **Error Handling** - Comprehensive error reporting and recovery

---

## 🚀 **Getting Started**

### **System Requirements**
- Windows 10/11 (64-bit)
- 4GB RAM minimum
- 100MB free disk space
- Optional: Barcode scanner for enhanced workflow

### **Installation**
1. Download `SpikeHarvest_Setup_v1.0.0.exe`
2. Run the installer as Administrator
3. Follow the installation wizard
4. Launch from Start Menu or Desktop shortcut

### **First Time Setup**
1. Import your existing CSV/Excel data file
2. Configure column mappings in Settings
3. Set your preferred envelope dimensions
4. Test print with a sample envelope

---

## ⌨️ **Keyboard Shortcuts**

| Shortcut | Action |
|----------|--------|
| `Ctrl+Shift+W` | Open Performance Analysis |
| `Ctrl+Shift+E` | Open Data Editor |
| `Enter` | Process current input |
| `Tab` | Navigate between input fields |

---

## 🔧 **Configuration Options**

### **Data Settings**
- Custom column names for Entry, Genotype, Barcode, etc.
- Default file paths and backup locations
- Data validation rules

### **Print Settings**
- Envelope dimensions (width/height in mm)
- Font sizes and styles
- QR code positioning and format
- Print preview options

### **Scanner Settings**
- Auto-advance modes
- Scanner instruction display
- Barcode format preferences

---

## 📋 **Sample Workflow**

1. **Import Data**: Load your specimen database
2. **Scan/Enter**: Input barcode or UID coordinates
3. **Verify**: Review specimen information
4. **Adjust**: Modify envelope count if needed
5. **Print**: Generate labeled envelopes
6. **Track**: Monitor progress via analytics

---

## 🐛 **Known Issues**
- Large datasets (>10,000 rows) may experience slower load times
- QR codes with special characters may require encoding adjustments
- Print preview window requires manual refresh after settings changes

---

## 🤝 **Support & Feedback**

### **Getting Help**
- **Documentation**: Check the included README.md
- **Issues**: Report bugs on [GitHub Issues](https://github.com/HollyFalcon/spike_harvest/issues)
- **Discussions**: Join conversations in [GitHub Discussions](https://github.com/HollyFalcon/spike_harvest/discussions)

### **Feature Requests**
We welcome suggestions for improvements! Please submit feature requests through GitHub Issues with the "enhancement" label.

---

## 👨‍💻 **Technical Information**

### **Built With**
- **Python 3.12** - Core application language
- **PyQt5** - Modern GUI framework
- **Pandas** - Data processing and analysis
- **Pillow** - Image processing for QR codes
- **OpenPyXL** - Excel file support

### **Architecture**
- **Modular Design** - Separated concerns for maintainability
- **Resource Management** - Efficient handling of files and assets
- **Error Recovery** - Robust error handling throughout
- **Cross-platform Ready** - Foundation for future Linux/Mac support

---

## 🎯 **What's Next?**

### **Planned Features (v1.1.0)**
- [ ] Multi-language support (French, Spanish)
- [ ] Cloud data synchronization
- [ ] Batch import/export wizard
- [ ] Advanced search and filtering
- [ ] Custom report templates

### **Long-term Goals**
- [ ] Web-based dashboard
- [ ] Mobile companion app
- [ ] Laboratory equipment integration
- [ ] API for third-party tools

---

## 📄 **License & Credits**

**Spike Harvest** is developed by Antoine Gagnon and distributed under the MIT License.

### **Acknowledgments**
- PyQt5 community for excellent documentation
- Beta testers who provided valuable feedback
- Research laboratories that inspired this tool

---

## 🔗 **Links**

- **Homepage**: [Spike Harvest Repository](https://github.com/HollyFalcon/spike_harvest)
- **Download**: [Latest Release](https://github.com/HollyFalcon/spike_harvest/releases/latest)
- **Documentation**: [User Guide](https://github.com/HollyFalcon/spike_harvest/wiki)
- **Source Code**: [View on GitHub](https://github.com/HollyFalcon/spike_harvest)

---

*Thank you for choosing Spike Harvest for your laboratory management needs! 🌾*

---

## 📝 **Installation Notes**

### **For IT Administrators**
- Application installs to `%ProgramFiles%\SpikeHarvest\`
- User data stored in `%USERPROFILE%\SpikeHarvest\`
- Registry entries for file associations (CSV files)
- Uninstaller available in Add/Remove Programs

### **Portable Version**
A portable version is also available that requires no installation:
1. Download `SpikeHarvest_Portable.zip`
2. Extract to any folder
3. Run `SpikeHarvest.exe` directly
4. All settings stored in application folder

---

**End of Release Notes**
