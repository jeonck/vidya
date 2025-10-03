## Project Overview

This project is a web application built with Python and Streamlit for analyzing stock data. It calculates and visualizes the VIDYA (Variable Index Dynamic Average) indicator, a type of moving average that dynamically adjusts to market volatility.

**Key Technologies:**

*   **Python:** The core programming language.
*   **Streamlit:** Used to create the interactive web interface.
*   **yfinance:** To download historical stock market data.
*   **Pandas:** For data manipulation and analysis.
*   **Plotly:** For creating interactive charts.

## Building and Running

To run this application, you need to have Python and the required libraries installed.

1.  **Install dependencies:**

    ```bash
    pip install streamlit yfinance pandas plotly
    ```

2.  **Run the application:**

    ```bash
    streamlit run app.py
    ```

    This will start a local web server and open the application in your browser.

## Development Conventions

*   The code is organized into a single file, `app.py`.
*   Functions are used to encapsulate the logic for calculating the CMO and VIDYA indicators.
*   The Streamlit UI is defined in the main part of the script.
*   User inputs for the stock ticker and analysis period are handled by Streamlit widgets.
*   The stock data is fetched from Yahoo Finance using the `yfinance` library.
*   The calculated VIDYA indicators and trading signals (golden crosses and dead crosses) are visualized using Plotly charts.
