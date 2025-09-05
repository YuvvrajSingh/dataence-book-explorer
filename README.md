# BookStore Orange - Full Stack Book Scraping Application

A complete full-stack application that scrapes book data from books.toscrape.com and provides a modern web interface to browse and search through the collected data.

## Project Overview

This project consists of three main components:
1. **Web Scraper**: Python script that extracts book data and images
2. **Backend API**: Node.js/Express REST API for data access
3. **Frontend**: React application with modern UI for browsing books

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Scraper   │───▶│   MongoDB       │◀───│   Backend API   │
│   (Python)      │    │   Database      │    │   (Node.js)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                        │
                                                        ▼
                                               ┌─────────────────┐
                                               │   Frontend      │
                                               │   (React)       │
                                               └─────────────────┘
```

## Quick Start

### Prerequisites
- Python 3.7+
- Node.js 14+
- MongoDB Atlas account (or local MongoDB)

### 1. Set up the Database
1. Create a MongoDB Atlas account
2. Create a database named `books_data`
3. Get your connection string

### 2. Run the Scraper
```bash
cd scraper
pip install -r requirements.txt
# Update MongoDB connection string in scrapper.py
python scrapper.py
```

### 3. Start the Backend
```bash
cd backend
npm install
# Create .env file with your MongoDB connection string
npm start
```

### 4. Start the Frontend
```bash
cd frontend
npm install
npm run dev
```

### 5. Access the Application
Open `http://localhost:5173` in your browser

## Project Structure

```
datence-webscrap/
├── scraper/
│   ├── scrapper.py       # Main scraping script
│   ├── requirements.txt  # Python dependencies
│   ├── images/          # Downloaded book covers
│   └── README.md        # Scraper documentation
├── backend/
│   ├── server.js        # Express API server
│   ├── package.json     # Node.js dependencies
│   ├── .env.example     # Environment template
│   └── README.md        # Backend documentation
├── frontend/
│   ├── src/             # React source code
│   ├── package.json     # Frontend dependencies
│   ├── vite.config.js   # Vite configuration
│   └── README.md        # Frontend documentation
└── README.md            # This file
```

## Features

### Web Scraper
- Extracts book data from books.toscrape.com
- Downloads and stores book cover images
- Handles pagination automatically
- Stores data in MongoDB
- Progress tracking and error handling

### Backend API
- RESTful API with pagination
- Book search and filtering
- Individual book details
- CORS enabled for frontend
- Environment-based configuration

### Frontend
- Modern React application with orange theme
- Responsive design for all devices
- Advanced search and filtering
- Book details view
- Pagination for large datasets
- Loading states and error handling

## Technology Stack

| Component | Technologies |
|-----------|-------------|
| **Scraper** | Python, BeautifulSoup, Requests, PyMongo |
| **Backend** | Node.js, Express, MongoDB Driver, CORS |
| **Frontend** | React 18, Vite, React Router, Axios |
| **Database** | MongoDB Atlas |
| **Styling** | CSS3, Bootstrap Icons |

## Data Flow

1. **Scraping**: Python scraper extracts data from books.toscrape.com
2. **Storage**: Data stored in MongoDB with book images saved locally
3. **API**: Node.js backend provides REST endpoints for data access
4. **Display**: React frontend fetches and displays data with search/filter capabilities

## Development Workflow

### Initial Setup
```bash
# Clone and set up the project
git clone <repository-url>
cd datence-webscrap

# Set up scraper
cd scraper
pip install -r requirements.txt

# Set up backend
cd ../backend
npm install
cp .env.example .env
# Edit .env with your MongoDB connection string

# Set up frontend
cd ../frontend
npm install
```

### Running the Application
```bash
# Terminal 1: Run scraper (one-time or as needed)
cd scraper
python scrapper.py

# Terminal 2: Start backend
cd backend
npm start

# Terminal 3: Start frontend
cd frontend
npm run dev
```

## Configuration

### MongoDB Setup
1. Create MongoDB Atlas account
2. Create cluster and database named `books_data`
3. Create collection named `books_scraped`
4. Get connection string and update in:
   - `scraper/scrapper.py`
   - `backend/.env`

### Environment Variables
Create `backend/.env`:
```env
MONGODB_URI=your_mongodb_connection_string
PORT=3000
DB_NAME=books_data
COLLECTION_NAME=books_scraped
```

## API Documentation

### Endpoints
- `GET /api/books` - Get paginated books with optional filters
- `GET /api/books/:id` - Get specific book details

### Example Usage
```javascript
// Get first page of books
fetch('http://localhost:3000/api/books?page=1&limit=20')

// Search books
fetch('http://localhost:3000/api/books?search=python&rating=5')

// Get specific book
fetch('http://localhost:3000/api/books/book_id')
```

## Deployment

### Backend Deployment
- Deploy to platforms like Heroku, Railway, or DigitalOcean
- Ensure MongoDB Atlas is accessible
- Set environment variables in production

### Frontend Deployment
- Build with `npm run build`
- Deploy to Netlify, Vercel, or similar platforms
- Update API endpoints for production

## Monitoring and Maintenance

### Scraper
- Run periodically to update book data
- Monitor for website structure changes
- Check image download success rates

### Backend
- Monitor API response times
- Check database connection health
- Monitor error rates and logs

### Frontend
- Monitor user experience metrics
- Check for browser compatibility issues
- Monitor API call success rates

## Troubleshooting

### Common Issues
1. **Database Connection**: Verify MongoDB connection strings
2. **CORS Errors**: Check frontend/backend URL configuration
3. **Port Conflicts**: Ensure ports 3000 and 5173 are available
4. **Dependency Issues**: Run `npm install` or `pip install -r requirements.txt`

### Performance Optimization
- Database indexing for faster queries
- API response caching
- Frontend code splitting
- Image optimization

## Contributing

1. Fork the repository
2. Create feature branches
3. Follow code style guidelines
4. Test thoroughly before submitting
5. Update documentation as needed

## License

This project is for educational purposes. Please respect the terms of service of the scraped website.

## Support

For issues and questions:
1. Check the README files in each folder
2. Review error logs in browser console and terminal
3. Verify all dependencies are installed
4. Ensure all services are running on correct ports
