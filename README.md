# WeChat Content Scraper

A Python-based tool for scraping and analyzing WeChat articles using Selenium and OpenAI.

## Features

- **Web Scraping**: Automated extraction of WeChat articles from Sogou WeChat search
- **Database Storage**: SQLite database for storing article metadata and content
- **Content Analysis**: AI-powered content classification, sentiment analysis, and structural analysis using OpenAI
- **Content Classification**: Categorizes articles into predefined professional categories
- **Sentiment Analysis**: Analyzes tone, sentiment, and emotional impact of content
- **Structural Analysis**: Breaks down content organization and key components
- **Batch Processing**: Handles large datasets with retry mechanisms and error handling

## Requirements

- Python 3.7+
- Chrome browser
- ChromeDriver
- OpenAI API key

## Installation

1. Clone this repository
2. Install required packages:
```bash
pip install selenium beautifulsoup4 sqlite3 pandas openai requests
```
3. Download and install ChromeDriver
4. Set your OpenAI API key as an environment variable:
```bash
export OPENAI_API_KEY="your-api-key-here"
```

## Usage

### 1. Database Setup
```python
setup_database('wechat_links.db')
```

### 2. Scrape WeChat Articles
```python
wechat_id = 'your_target_account'
get_wechat_links(wechat_id, max_links=100, db_name='wechat_links.db')
```

### 3. Extract Full Content
```python
extract_and_save_content('wechat_links.db')
```

### 4. Classify Content
```python
main('wechat_links.db')  # Runs content classification
```

### 5. Export Data
```python
# Export to Excel
df = pd.read_sql_query("SELECT * FROM wechat_links", conn)
df.to_excel('wechat_links.xlsx', index=False)
```

## Database Schema

The SQLite database contains a `wechat_links` table with the following columns:
- `id`: Primary key
- `link`: Article URL
- `heading`: Article title
- `summary`: Article summary
- `date`: Publication date
- `content`: Full article content
- `wechat_id`: Source WeChat account ID
- `tag`: Content classification tag
- `Structure`: AI-generated structural analysis
- `Emotions`: AI-generated sentiment and emotional impact analysis
- `one_sentence`: AI-generated comprehensive summary

## Content Categories

Articles are automatically classified into these categories:
- **Industry News**: Official announcements and factual news
- **Career Development**: Professional growth and skill development
- **Industry Analysis**: Data-driven market discussions
- **Success Stories**: Individual achievement examples
- **Resource Compilation**: Collections of opportunities and tools
- **Market Intelligence**: Job market and recruitment analysis

## Important Notes

- **Rate Limiting**: The scraper includes random delays to avoid being blocked
- **Error Handling**: Robust error handling for database locks and network issues
- **Ethical Use**: This tool is designed for educational and research purposes
- **API Costs**: Be mindful of OpenAI API usage costs when processing large datasets

## Legal Disclaimer

This tool is for educational and research purposes only. Users are responsible for:
- Complying with website terms of service
- Respecting rate limits and server resources
- Following applicable laws and regulations regarding web scraping
- Obtaining necessary permissions before scraping content

## License

This project is provided as-is for educational purposes. Please use responsibly and ethically.