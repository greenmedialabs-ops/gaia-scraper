# Google Maps Scraper

A fully functional web application for extracting business data from Google Maps.

## Features

- **Search Interface**: Search for businesses by type and location
- **Data Extraction**: Extract business name, address, phone, rating, reviews, category, and website
- **Export Options**: Download results as CSV or JSON files
- **Modern UI**: Built with Next.js, React, TailwindCSS, and shadcn/ui components
- **Responsive Design**: Works on desktop and mobile devices

## Installation

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3001](http://localhost:3001) in your browser

## Usage

1. Enter a search query (e.g., "restaurants in New York")
2. Click the Search button or press Enter
3. View the scraped business results
4. Export data as CSV or JSON using the export buttons

## Technology Stack

- **Next.js 14**: React framework with App Router
- **React 18**: UI library
- **TypeScript**: Type safety
- **TailwindCSS**: Utility-first CSS framework
- **shadcn/ui**: High-quality UI components
- **Lucide React**: Icon library

## API Endpoint

The application uses a POST endpoint at `/api/scrape` that accepts a JSON body with a `query` parameter and returns scraped business data.

**Note**: The current implementation uses simulated data for demonstration purposes. To implement real Google Maps scraping, you would need to integrate with a scraping library like Puppeteer or use the Google Places API.

## Future Enhancements

- Real Google Maps scraping integration
- Pagination for large result sets
- Advanced filtering options
- Data visualization
- User authentication and saved searches
- Rate limiting and caching
