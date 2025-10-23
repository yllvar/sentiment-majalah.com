# Ai Sentiment Analysis Scraper 4 Majalah.com

A web scraper that extracts classified posts from Majalah.com and performs sentiment analysis using deepseek-ai/DeepSeek-R1-Distill-Llama-70B-free on Together.ai's.

## Features

- **Web Scraping**:
  - Handles dynamic content with Playwright
  - Multiple selector strategies with fallbacks
  - Pagination support
  - Error recovery and debugging

- **Sentiment Analysis**:
  - Uses Together.ai's DeepSeek-R1-Distill-Llama-70B model
  - Rate limiting and retry logic
  - Classifies text as positive, negative, or neutral

- **Data Processing**:
  - Concurrent processing with asyncio
  - CSV export with timestamps
  - Append mode for interrupted runs

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/sentimen-majalah.git
cd sentimen-majalah
```

2. Install dependencies:
```bash
pip install -r requirements.txt
playwright install
```

3. Set up environment variables:
```bash
echo "TOGETHER_API_KEY=your_api_key_here" > .env
```

## Usage

Run the Jupyter notebook:
```bash
jupyter notebook sentimen-majalah.ipynb
```

Or run as a Python script:
```bash
python run_scraper.py
```

## Configuration

Modify these variables in the notebook:
```python
THREADS = [
    "https://www.majalah.com/?classifieds.diskusi-bisnes",
    # Add more threads as needed
]
BATCH_SIZE = 3  # API calls per batch
CONCURRENT_THREADS = 2  # Parallel scraping threads
```

## Output

The scraper generates CSV files with these columns:
- `thread`: Source URL
- `title`: Post title
- `date`: Post date
- `body`: Post content
- `sentiment`: Analyzed sentiment
- `scraped_at`: Timestamp

## Troubleshooting

1. **No posts found**:
   - Check if website structure changed
   - Review debug screenshots in project directory
   - Update selectors in `scrape_thread()`

2. **API errors**:
   - Verify API key in .env
   - Reduce BATCH_SIZE if rate limited
   - Check Together.ai service status

## License

MIT License - See LICENSE for details
