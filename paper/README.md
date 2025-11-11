# Regional Comment Classification Project

This project focuses on collecting and analyzing comments from Reddit and YouTube to build a regional classification system that can identify whether a comment is likely from Chinese, Indian, or Japanese users based on linguistic patterns and content.

## 🎯 Project Overview

The goal is to create a machine learning dataset and classification system that can:
- Collect comments from Reddit and YouTube platforms
- Label comments by region (Chinese, Indian, Japanese)
- Clean and preprocess text data for ML training
- Build classification models for regional identification

## 📊 Dataset Collection

### Sources
1. **Reddit Comments**: 
   - Subreddits: r/china, r/chineselanguage, r/chineselearning
   - Subreddits: r/japan, r/learnjapanese, r/japaneselanguage  
   - Subreddits: r/india, r/indianlanguage, r/indianprogramming
   - Total collected: 5,240 comments

2. **YouTube Comments**:
   - Regional content videos from China, India, Japan
   - Multiple attempts with different API approaches
   - Faced quota limitations and API restrictions

### Data Processing Pipeline

1. **Text Cleaning**:
   - Lowercase conversion
   - URL removal
   - Special character removal
   - Stop word filtering
   - Emoji handling (optional)

2. **Label Encoding**:
   - Chinese: 0
   - Indian: 1  
   - Japanese: 2

3. **Train/Test Split**:
   - 80% training, 20% testing
   - Stratified sampling to maintain class balance

## 📁 Project Structure

```
paper/
├── data.ipynb                    # Main data collection notebook
├── reddit_comments_labeled.csv     # Raw Reddit data with region labels
├── youtube_comments_labeled.csv   # Raw YouTube data with region labels
├── reddit_comments_cleaned.csv    # Cleaned Reddit comments
├── youtube_comments_cleaned.csv   # Cleaned YouTube comments
├── merged_comments.csv           # Combined dataset
├── optimized_dataset.csv         # Final ML-ready dataset
├── processed_comments.csv        # Additional processed data
├── sampled_5000_commentsI.csv # Sampled dataset for testing
└── README.md                    # This documentation
```

## 🔧 Technical Implementation

### Libraries Used
- `praw`: Reddit API wrapper
- `googleapiclient`: YouTube Data API
- `pandas`: Data manipulation
- `nltk`: Natural language processing
- `sklearn`: Machine learning preprocessing
- `re`: Regular expressions
- `emoji`: Emoji handling

### API Challenges Encountered
1. **YouTube API Quota Limits**: Frequent 403 errors due to quota exceeded
2. **Video ID Validation**: Some video IDs returned 404 errors
3. **Rate Limiting**: Implemented delays and retry mechanisms
4. **Alternative Approaches**: Attempted web scraping and yt-dlp

## 📈 Data Statistics

### Reddit Dataset
- **Total Comments**: 5,240
- **Regions**: Chinese, Indian, Japanese
- **Training Samples**: 4,192
- **Test Samples**: 1,048

### Processing Results
- Successfully cleaned and labeled Reddit data
- YouTube data collection partially completed due to API limitations
- Created multiple processed datasets for different use cases

## 🚀 Usage

### Data Collection
```python
# Reddit data collection
import praw
reddit = praw.Reddit(client_id="YOUR_ID", client_secret="YOUR_SECRET", user_agent="YOUR_AGENT")

# YouTube data collection  
from googleapiclient.discovery import build
youtube = build("youtube", "v3", developerKey="YOUR_API_KEY")
```

### Data Cleaning
```python
# Text preprocessing
def clean_text(text):
    text = text.lower()
    text = re.sub(r"http\S+|www.\S+", "", text)
    text = re.sub(r"[^a-z\s]", "", text)
    return text.strip()
```

## 🎯 Next Steps

1. **Model Development**: Train classification models on the cleaned dataset
2. **Feature Engineering**: Extract linguistic features specific to each region
3. **Performance Evaluation**: Test model accuracy across different regions
4. **Deployment**: Create API for regional comment classification

## ⚠️ Known Issues

- YouTube API quota limitations prevent large-scale data collection
- Some video IDs become invalid over time
- Regional classification may have biases based on content topics
- Age-based classification attempts were incomplete

## 📝 Notes

- The project demonstrates comprehensive data collection and preprocessing
- Multiple approaches tried for YouTube data collection
- Reddit data collection was successful and complete
- All datasets are properly labeled and cleaned for ML use

## 🔐 API Keys

**Important**: API keys used in this notebook are examples and should be replaced with your own credentials:
- Reddit API: Create at https://www.reddit.com/prefs/apps
- YouTube API: Create at https://console.developers.google.com/

---

*This project serves as a foundation for regional text classification and demonstrates the challenges of cross-platform data collection.*