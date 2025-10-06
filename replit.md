# Student Dashboard

## Overview

This is a Flutter-based student dashboard application that provides a complete school management interface with data visualization and metrics tracking. The project is built using Flutter's cross-platform framework and deployed as a web application. It features a comprehensive dashboard with user profile, class timeline, quick access features, assignments, attendance tracking with pie charts, class schedule, and announcements.

## Recent Changes

**October 6, 2025**: Completed student dashboard implementation
- Built complete UI matching design specifications with all sections
- Implemented header with user profile, greeting banner "Hello Zero", and weekday timeline
- Created Quick Access grid with 8 feature icons (Assignments, Transport, Library, Health Track, Timetable, Results, Notice, Payments)
- Added Assignments section with subject cards
- Integrated attendance pie chart using fl_chart
- Built bottom navigation with today's class schedule
- Added announcements section
- Cleaned up dependencies: removed unused packages (font_awesome_flutter, intl, cupertino_icons)
- Configured workflow to serve built web app via Python HTTP server on port 5000

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: Flutter (Dart)
- **Rendering Target**: Web platform (primary deployment target)
- **UI Toolkit**: Material Design widgets with Material Icons
- **Color Scheme**: Green accent theme (#00A86B)
- **Typography**: Poppins font family via Google Fonts
- **Rationale**: Flutter provides a single codebase that compiles to web, mobile, and desktop. The web build is served as static files for optimal performance.

**Data Visualization**
- **Library**: fl_chart package (v0.68.0)
- **Purpose**: Renders the attendance pie chart showing Present/Absent/Leave percentages
- **Rationale**: fl_chart is a native Flutter charting library that provides good performance and customization options without external dependencies

**Typography**
- **Library**: google_fonts package (v6.2.1)
- **Font Family**: Poppins
- **Purpose**: Consistent typography across all platforms
- **Rationale**: Provides easy access to Google's font library with automatic font loading

**Build System**
- **Compiler**: dart2js (Dart-to-JavaScript compiler)
- **Renderer**: CanvasKit (Skia-based rendering engine)
- **Deployment**: Static files served via Python HTTP server
- **Pros**: CanvasKit provides consistent rendering across browsers with better performance for complex graphics
- **Cons**: Larger initial download size compared to HTML renderer

### State Management

The project uses Flutter's default state management approach (StatefulWidget/setState pattern). No advanced state management libraries (Provider, Riverpod, Bloc) are used, as the dashboard currently displays static data.

### Code Quality

**Linting**: flutter_lints package (version 5.0.0)
- **Purpose**: Enforces Dart/Flutter coding standards and best practices
- **Rationale**: Maintains code quality and consistency across the project

## External Dependencies

### Package Dependencies

1. **fl_chart** (v0.68.0): Chart and graph visualization library used for the attendance pie chart
2. **google_fonts** (v6.2.1): Typography management for Poppins font family

### Build Dependencies

1. **flutter_lints** (v5.0.0): Static analysis and linting
2. **flutter_test**: Testing framework (Flutter default)

### Web Technologies

1. **CanvasKit**: Skia-based rendering engine compiled to WebAssembly
2. **Service Worker**: Offline support and caching for web deployment
3. **Progressive Web App (PWA)**: Web manifest configured for installable web app experience

### Deployment Configuration

**Workflow**: Flutter App
- **Build Command**: `flutter build web --release`
- **Serve Command**: `cd student_dashboard/build/web && python3 -m http.server 5000 --bind 0.0.0.0`
- **Port**: 5000 (only port accessible in Replit environment)
- **Rationale**: Static file serving provides better stability than Flutter's development server in the Replit environment

## UI Components

### Dashboard Sections

1. **Header Navigation**
   - Hamburger menu
   - "Home" title
   - Profile icon with badge
   - Notification bell
   - Settings gear icon

2. **Greeting Banner**
   - User greeting: "Hello Zero"
   - Class information: "8th Class - 900 - Class - ID Section - A"
   - Weekday timeline with current day highlighted (Monday in green)

3. **Quick Access Grid** (8 features in 4x2 layout)
   - Assignments (green)
   - Transport (amber)
   - Library (teal)
   - Health Track (light blue)
   - Timetable (teal)
   - Results (amber)
   - Notice (teal)
   - Payments (light blue)

4. **Assignments Section**
   - Three subject cards: English, Chemistry, Maths
   - Each card shows submission deadline and days remaining

5. **Overall Attendance**
   - Pie chart visualization showing Present/Absent/Leave percentages
   - Color-coded legend with percentage values

6. **Bottom Navigation with Today's Classes**
   - Two class cards showing subject, time, and location

7. **Announcements & Notices**
   - Two announcement cards with icon, title, and relative time

## Data Architecture

### No Backend/Database

Currently, the application is frontend-only with no backend API integration or database layer. All data displayed is hardcoded in the Flutter application for demonstration purposes. Future enhancements may include:
- REST API or GraphQL integration for dynamic data
- Authentication service integration (Replit Auth)
- Database connection for persistent storage
- Real-time updates for class schedule and announcements
