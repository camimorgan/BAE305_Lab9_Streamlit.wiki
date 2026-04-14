# Laboratory Report for Lab 9 of BAE305 Spring 2026

# Lab 9 – Python and AI

By: Evie Hamilton and Cami Morgan

Submitted April 13, 2026

# Introduction

The goal of this lab is to develop a software using AI to create various Python functions that search a database, locate specific information, and display that information in an organized manner. We used Streamlit in Python to turn scripts into interactive web applications, and we used an IDE to make a code for the Python program. 

# Materials

• A Computer with internet access

• A Python compiler and IDE like Google Colab

# Methods

**Task 1:** Generating a Map

Assembly: First, we downloaded the USGS station database named station.csv given to us in the lab 9 assignment and looked through its contents in excel. Then we chose Google Colab as our IDE and located the Colab Gemeni chat window to code our Python program. 

Tests: After opening the chat window, we input the dataset we downloaded and asked Colab Gemeni to filter the dataset for names of water quality measurement sites and display the location information for all sites without repetition. Then we asked Colab Gemeni to make a map pinpointing each station location in the database. We recorded every prompt that we asked the chat in order to get our desired result. 

**Task 2:** Plotting Results from Database

Assembly: We downloaded the other database named narrowresult.csv from the lab 9 assignment and opened it in excel to examine its contents. Just like the previous task, we continued to use Google Colab to generate a Python function that accesses that database and create our desired organized data. 

Tests: First, we asked Colab to use our database to make a graph that plots the data for a specific water quality characteristic and has a different colored line for each station's data on that characteristic. The graph also needed to include the Y-axis representing the measured values and the X-axis representing time. We then asked Colab to make another graph similar to the first one, but this one would display two water quality characteristics shown on the left- and right-hand side of the graph. We continued to record our chat prompts including those that helped get the graphs to look the exact way we wanted since Colab doesn't always do exactly what you envisioned when you ask your first prompt. 

**Task 3:** Developing Streamlit App

Assembly: We set up a streamlit account through streamlit.io, signed in with Github, and followed the rest of the setup steps in the lab 9 manual. Once we were on Streamlit's portal, we went back onto our Github tab and followed the steps in the lab 9 manual to create our app. We made sure to rename our URL to something simple and easy to type into a browser. Once the app was created properly, we clicked the pencil icon which allowed us to edit the functionalities of the app and opened up the Github Codespaces environment. 

Tests: We first asked our LLM AI, Google Colab, to help us generate the app for Streamlit, and we copied and pasted that into our streamlit file that we created in Github. We needed to create a code that would allow our app to access both databases used in the first and second tasks, allow the user to search for a specific characteristic, display a map with the station locations pertaining to the characteristic selected, and a graph with a trendline of the contamination in each station shown on the map similar to the graph we created in our first task. Once we got a code from our first prompt in Colab, and pasted it into our streamlit file, we just used the AI environment within out app editor to debug our code to get our desired result. Just like the previous two tasks, we recorded our initial prompts and those that we used to debug our app. Lastly, we had Dr. Jarro open up our app on a browser using the simplified URL we created to test if our app worked properly. 

# Results

**Task 1:** Generating a Map

This task was a great introduction to using Google Colab as well as Gemini to assist us with creating effective code. After linking the station.csv supplemental data sets, we worked with Gemini to figure out how to produce the map that we wanted for this Task in the lab manual. After a few attempts and prompts to give to Gemini, we were quickly able to build and run code to produce a map that would put each location from the dataset onto it with a marker. With this task, we began to learn how to word our prompts into Gemini to make sure our needs for the outcome were communicated. The prompts we used, the goal for each prompt, screenshots of the map, and the code used for this task can be found below.

_Tables 1-2: Prompts for Task 1_

|  |  |
| --- | --- |
| **Goal** | To create initial code to analyze the documents we uploaded and output a map with every listed location on said map. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "generate a python function that accesses the database, filters for the names of water quality sites, and displays the location information for all sites without repetition" |

|  |  |
| --- | --- |
| **Goal** | Our first prompt did not output in the correct format, so we needed to tell Gemini once again to create a map to pinpoint each station listed in the datasets provided, asking this in a different way. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "create a map that pinpoints every station in the database" |

_Figure 1: Screenshot of the Google Colab utilized, parts of used code and Gemini chat can be seen in image as well._

![IMG1](https://github.com/user-attachments/assets/1081b0b0-21b9-4cf0-8370-07e1a586d6c9)

_Figure 2: Map pinpointing all locations from the supplied datasets._

![IMG2](https://github.com/user-attachments/assets/b4eb82bf-a807-4dfe-80e4-d823f74ec07e)

_Code 1_

```

import pandas as pd

def get_unique_water_quality_locations(file_path):
    """
    Accesses a CSV database, filters for water quality sites, and displays
    their unique location information.

    Args:
        file_path (str): The path to the CSV file containing station data.
    """
    try:
        df = pd.read_csv(file_path)

        # --- IMPORTANT: Please inspect your '/content/station.csv' file
        # to identify the correct column names for filtering and location information. ---

        # 1. Identify the column that indicates the 'type' of site
        #    and the value that represents 'Water Quality'.
        #    Common column names might be 'site_type', 'type', 'category', 'description', 'station_type', 'purpose'.
        #    Common values might be 'Water Quality', 'WQ', 'Environmental Monitoring', 'Stream Gauge', etc.
        #
        #    Replace 'YOUR_SITE_TYPE_COLUMN_NAME' with the actual column name from your CSV.
        #    Replace 'YOUR_WATER_QUALITY_VALUE' with the actual value used to identify water quality sites.
        #    Example: site_type_column_name = 'station_type'
        #             water_quality_value = 'Water Quality Monitoring'
        site_type_column_name = 'station_type' # Placeholder: Please update this!
        water_quality_value = 'Water Quality'  # Placeholder: Please update this!

        # Filtering logic:
        # We will attempt to filter if the column exists and contains the specified value.
        water_quality_sites_df = pd.DataFrame()
        if site_type_column_name in df.columns:
            # Using .str.contains for a more flexible match (case-insensitive)
            # If you need an exact match, use: df[df[site_type_column_name] == water_quality_value]
            water_quality_sites_df = df[df[site_type_column_name].str.contains(water_quality_value, case=False, na=False)]

            if water_quality_sites_df.empty:
                print(f"Warning: No sites found matching '{water_quality_value}' in column '{site_type_column_name}'.")
                print("If this is unexpected, please verify the column name and value in your CSV.")
                print("Proceeding to display unique locations from all available sites.")
                display_df = df
            else:
                print(f"Found {len(water_quality_sites_df)} water quality sites.")
                display_df = water_quality_sites_df
        else:
            print(f"Warning: Column '{site_type_column_name}' not found in the CSV. Cannot filter for water quality sites.")
            print("Proceeding to display unique locations from all available sites.")
            display_df = df

        # 2. Identify the columns that contain location information.
        #    Common column names might be 'site_name', 'latitude', 'longitude', 'address', 'location_description'.
        #    Replace these placeholders with the actual column names from your CSV.
        location_columns = [
            'station_name', # Placeholder: Please update this!
            'latitude',     # Placeholder: Please update this!
            'longitude'     # Placeholder: Please update this!
            # Add or remove columns as needed, e.g., 'address', 'city', 'state'
        ]

        # Filter out location columns that do not exist in the DataFrame
        existing_location_columns = [col for col in location_columns if col in display_df.columns]

        if not existing_location_columns:
            print("Error: No valid location columns found after checking your specified columns.")
            print("Please ensure at least one of your specified `location_columns` exists in the CSV.")
            print("The available columns in your CSV are:", df.columns.tolist())
            return

        # Select location information and drop duplicates
        unique_locations = display_df[existing_location_columns].drop_duplicates()

        if unique_locations.empty:
            print("No unique location information found.")
        else:
            print("\nUnique Water Quality Site Locations:")
            # Using to_string to print the entire DataFrame without truncation
            print(unique_locations.to_string(index=False))

    except FileNotFoundError:
        print(f"Error: The file '{file_path}' was not found.")
    except Exception as e:
        print(f"An error occurred: {e}")

# To use this function, call it with the path to your CSV file.
# For example:
# get_unique_water_quality_locations('/content/station.csv')

```
_Code 2_

```

import pandas as pd
import folium

# Load the station data
try:
    df = pd.read_csv('/content/station.csv')
    print("Successfully loaded /content/station.csv")
except FileNotFoundError:
    print("Error: The file '/content/station.csv' was not found.")
    df = pd.DataFrame() # Create an empty DataFrame to prevent errors
except Exception as e:
    print(f"An error occurred while loading the CSV: {e}")
    df = pd.DataFrame()

```
_Code 3_

```

# Identify potential latitude and longitude columns
lat_cols = ['latitude', 'lat', 'station_latitude', 'LatitudeMeasure']
lon_cols = ['longitude', 'lon', 'station_longitude', 'LongitudeMeasure']

latitude_col = None
longitude_col = None

for col in lat_cols:
    if col in df.columns:
        latitude_col = col
        break

for col in lon_cols:
    if col in df.columns:
        longitude_col = col
        break

if latitude_col and longitude_col:
    # Drop rows where latitude or longitude are missing
    df_map = df.dropna(subset=[latitude_col, longitude_col]).copy()

    if not df_map.empty:
        # Get the approximate center of the stations for initial map view
        center_lat = df_map[latitude_col].mean()
        center_lon = df_map[longitude_col].mean()

        # Create a folium map centered around the average location
        station_map = folium.Map(location=[center_lat, center_lon], zoom_start=6)

        # Add markers for each station
        for index, row in df_map.iterrows():
            popup_text = f"Station: {row.get('MonitoringLocationName', 'N/A')}<br>Lat: {row[latitude_col]:.2f}<br>Lon: {row[longitude_col]:.2f}"
            folium.Marker(
                location=[row[latitude_col], row[longitude_col]],
                popup=popup_text,
                tooltip=row.get('MonitoringLocationName', 'Station')
            ).add_to(station_map)

        # Display the map
        display(station_map)
        print(f"Map created with {len(df_map)} stations using '{latitude_col}' and '{longitude_col}' columns.")
    else:
        print("No valid latitude and longitude data found after dropping missing values.")
else:
    print("Could not find suitable latitude and/or longitude columns in the dataset.")
    print("Available columns:", df.columns.tolist())
    print("Please ensure your CSV has columns like 'latitude' and 'longitude' or similar.")

```

**Task 2:** Plotting Results from Database

First, we linked the narrowresult.csv file so we could use data from this set in addition to the station.csv file. The goal of this task was to be able to extract specific information from a large dataset, in this case to create a graph containing data from two different Characteristics from the data set. Unlike with the first task, this task required more troubleshooting and communication with the Gemini tool to produce code that would extract information regarding two characteristics, then graphing them in a clear and easily readable way. Below, we included all of our prompts to Gemini, including a brief statement outlining the goal for that prompt (see Tables listed below). For this entire process thus far, we utilized Gemini 2.5 Flash. This task was a great opportunity for us to fine tune our prompts to Gemini to make sure our thoughts were communicated clear enough for Gemini to understand. After this process, we were able to successfully create code to analyze the given data set and produce a graph which displays Temperature and Dissolved Oxygen (DO) sorted by location, which can be found below in Figure 3. Though they are just barely visible since they're white, characteristic 2 is marked with white x's that can be seen when the picture is zoomed in. Our corresponding code can be found below as well.

_Tables 3-17: Prompts for Task 2_

|  |  |
| --- | --- |
| **Goal** | This aimed to create initial code to access the database, filter through the characteristics from the datasets, and plot their results. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "generate a python function that accesses the database, filters for a desired water quality characteristic, and plots the results" |

|  |  |
| --- | --- |
| **Goal** | We were not specific enough in our prompt above, so this prompt aims to be more specific about the parameters we desired for our graph. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "each site should be represented as a separate line with a different color, where the y axis represents the measured values, and the x axis represents time" |

|  |  |
| --- | --- |
| **Goal** | This prompt aimed to tell Gemini where to source the characteristics within the provided datasets. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "please use CharacteristicName column for the characteristics we would like to plot." |

|  |  |
| --- | --- |
| **Goal** | We initially attempted to plot every single characteristic on its own graph as a way to troubleshoot the code. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "please show each characteristic on a different graph" |

|  |  |
| --- | --- |
| **Goal** | We wanted to change the code to allow the user to be able to choose two characteristics to plot on the same graph. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "modify the code to ask the user for two characteristics, and to plot those on the same graph with the x axis representing time and the y axes representing the two characteristics." |

|  |  |
| --- | --- |
| **Goal** | We asked Gemini not to average the values for each date, since this is what it outputted initially. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "do not average the value of each characteristic per date" |

|  |  |
| --- | --- |
| **Goal** | This was our attempt to "start over" with the code, since we were not seeing the results we desired from the previous prompts provided. We used a similar prompt compared to the first prompt we used in Task 2 above (Table 3). |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "please generate a python function that accesses the database, filters for a desired water quality characteristic, and plots the results. each site should be represented as a separate line with a different color, where the y axis represents the measured values and the x axis represents time." |

|  |  |
| --- | --- |
| **Goal** | Here, we once again asked Gemini to plot two characteristics on the same plot instead of just one characteristic. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "modify the code such that the user can ask for two characteristics at the same time. please use dots for the first characteristic, and x's for the second characteristic." |

|  |  |
| --- | --- |
| **Goal** | We were not seeing the type of graph we had initially hoped for, so we needed to clarify our expectations for our graph, which was for the graph with two characteristics to closely resemble the graph with one characteristic just before. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "please make the same type of graph as you did when there was only one characteristic plotted against time. the only thing that needs to change is to have two characteristics plotted, not just one." |

|  |  |
| --- | --- |
| **Goal** | This prompt aimed to be more specific about how we wanted the data from each characteristic to be distinguished on the graph. The code had all x's in white, which made them hard to see to the point that we thought the code was missing the portion to make the second characteristic marked by x's. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "each site should be represented as a separate line with a different color. all lines for characteristic 1 should have circles over them, and all lines for characteristic 2 should have x's over them on the graph." |

|  |  |
| --- | --- |
| **Goal** | This prompt aimed to troubleshoot by double checking if this was an issue within our code. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "do not plot non-numbers, and clean the data if needed." |

|  |  |
| --- | --- |
| **Goal** | In this prompt, we explicitly stated the fact that we were unable to see the x's marking the data from the second characteristic, hoping Gemini could fix it to have the x's be more visible in the outputted graph. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "i do not see x's on the data points corresponding with characteristic 2." |

|  |  |
| --- | --- |
| **Goal** | This prompt aimed to reconnect each data point from the same location and characteristic, as our previous prompts somehow erased this aspect of the graph. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "this graph is not showing me the lines to connect each data point corresponding to a specific site." |

|  |  |
| --- | --- |
| **Goal** | This prompt was more specific about the desired outcome of our graph. |
| **Model** | Gemini 2.5 Flash|
| **Prompt** | "Update the plot to connect observations for each site using the linestyle parameter" |

|  |  |
| --- | --- |
| **Goal** | Once again, we could not see the x's for characteristic 2 lines, so we clarified our desire to see the x's more clearly in this prompt. |
| **Model** | Gemini 2.5 Flash|
| **Prompt** | "please make the x's for characteristic 2 in the same color as it's corresponding line." |

_Figure 3: Screenshot of our graph plotting Temperature and Dissolved Oxygen (DO) on a single graph._

![IMG3](https://github.com/user-attachments/assets/f8474ef8-ce2b-4ae8-abb3-f2cfe155fb33)

_Code 4_

```

# Example usage: Replace 'YOUR_CHARACTERISTIC_1_NAME' and 'YOUR_CHARACTERISTIC_2_NAME' with desired characteristics
plot_two_characteristics_time_series(
    file_path='/content/narrowresult.csv',
    characteristic_name1='Temperature, water', # e.g., 'Temperature'
    characteristic_name2='Dissolved oxygen (DO)', # e.g., 'Dissolved oxygen (DO)'
    characteristic_column_name='CharacteristicName',
    value_column_name='ResultMeasureValue',
    date_column_name='ActivityStartDate'
)

```
_Code 5_

```

plot_two_characteristics_time_series(
    file_path='/content/narrowresult.csv',
    characteristic_name1='Temperature, water',
    characteristic_name2='Dissolved oxygen (DO)',
    characteristic_column_name='CharacteristicName',
    value_column_name='ResultMeasureValue',
    date_column_name='ActivityStartDate',
    site_id_column_name='MonitoringLocationIdentifier'
)

```

**Task 3:** Developing Streamlit App

This task asked us to create a Streamlit app that allows the user to choose from a list of characteristics from uploaded datasets, select the desired ranges for that characteristic, and display a map showing the locations of stations where characteristics of that range are present during the time frame. After setting up the Streamlit environment and creating a new Github repository, we asked Gemini within the same Google Colab workspace to create a Streamlit app to allow the user to upload previously used databases, modify the ranges, and update a map with locations showing stations where those characteristics were present during the time frame. Our exact prompt can be found below in Table 18. After this, we pasted the result into the streamlit_app.py file. At this point, we needed to make sure all the required libraries were installed to be used for our app. Using the local chat within the editing space for the Streamlit app, we worked to figure out which libraries we were missing, and allowed it to install these libraries. Since we worked through every error message the chat box gave us without typing worded prompts into the chat box, there are no additional prompts listed below for this task. One at a time, we worked through fixing each error to make sure the app would function properly in the Simple Browser. In the requirements.txt tab in this repository, each of our utilized libraries can be found in list form. After all error messages were gone and the app functioned properly in the Simple Browser, we were ready to run the app, and allow Dr. Jarro to use the app on his personal device. All files used for this Task can be found within this repository. The prompt we used as well as the produced code, Code 6, can be found below. Finally, there is a link to our Streamlit app that can also be found below.

_Table 18: Prompts for Task 3_

|  |  |
| --- | --- |
| **Goal** | This was the prompt we used to have Gemini create a Streamlit app to perform the specific tasks we desired for this task. |
| **Model** | Gemini 2.5 Flash |
| **Prompt** | "develop a Streamlit app that allows the user to upload both databases used in Part 1 and 2, to search for a characteristic in the databases. Once a characteristic has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the characteristic within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown." |

Within the workspace for the Streamlit app, we worked through any error messages we received to finally produce a working app. No additional prompts were used to accomplish this. Each time an error message popped up, we allowed the local AI tool to carry out its recommended function to resolve the error each time. 

https://bae305lab9sl.streamlit.app/

_Code 6_

```

import streamlit as st
import pandas as pd
import folium
from streamlit_folium import st_folium
import matplotlib.pyplot as plt
import seaborn as sns

# --- Helper Functions ---

@st.cache_data
def load_data(uploaded_file):
    if uploaded_file is not None:
        try:
            df = pd.read_csv(uploaded_file)
            return df
        except Exception as e:
            st.error(f"Error loading file: {e}")
            return pd.DataFrame()
    return pd.DataFrame()

def generate_station_map(station_df, lat_col, lon_col, station_ids_to_highlight=None):
    if station_df.empty or not lat_col or not lon_col:
        return None

    df_map_source = station_df.copy()

    # Filter to only include stations that are in station_ids_to_highlight if provided
    if station_ids_to_highlight is not None and len(station_ids_to_highlight) > 0:
        df_map_source = df_map_source[df_map_source['MonitoringLocationIdentifier'].isin(station_ids_to_highlight)]
        if df_map_source.empty:
            st.warning("No stations found matching the selected characteristic and ranges to display on map.")
            return None

    # Drop rows where latitude or longitude are missing
    df_map = df_map_source.dropna(subset=[lat_col, lon_col]).copy()

    if df_map.empty:
        st.warning("No valid latitude and longitude data found after filtering for map display.")
        return None

    # Ensure lat/lon are numeric
    df_map[lat_col] = pd.to_numeric(df_map[lat_col], errors='coerce')
    df_map[lon_col] = pd.to_numeric(df_map[lon_col], errors='coerce')
    df_map.dropna(subset=[lat_col, lon_col], inplace=True)

    if df_map.empty:
        st.warning("All latitude/longitude values became invalid after conversion for map display.")
        return None

    center_lat = df_map[lat_col].mean()
    center_lon = df_map[lon_col].mean()

    station_map = folium.Map(location=[center_lat, center_lon], zoom_start=6)

    for index, row in df_map.iterrows():
        popup_text = f"Station: {row.get('MonitoringLocationName', 'N/A')}<br>ID: {row.get('MonitoringLocationIdentifier', 'N/A')}<br>Lat: {row[lat_col]:.2f}<br>Lon: {row[lon_col]:.2f}"
        folium.Marker(
            location=[row[lat_col], row[lon_col]],
            popup=popup_text,
            tooltip=row.get('MonitoringLocationName', 'Station')
        ).add_to(station_map)
    return station_map

def plot_characteristic_trend(df_filtered_data, characteristic_name, value_col, date_col, site_id_col):
    if df_filtered_data.empty:
        st.warning(f"No data available to plot trend for '{characteristic_name}'.")
        return None

    fig, ax = plt.subplots(figsize=(14, 7))
    sns.lineplot(
        x=date_col,
        y=value_col,
        hue=site_id_col,
        data=df_filtered_data,
        marker='o',
        linestyle='-',
        dashes=False,
        alpha=0.8,
        markersize=6,
        ax=ax
    )
    ax.set_xlabel('Date')
    ax.set_ylabel(f'{characteristic_name} Value')
    ax.set_title(f'Trend of {characteristic_name} over Time (Filtered Stations)')
    ax.tick_params(axis='y')
    ax.grid(True, linestyle='--', alpha=0.7)
    ax.tick_params(axis='x', rotation=45)
    ax.legend(title='Station ID', bbox_to_anchor=(1.05, 1), loc='upper left')
    plt.tight_layout()
    return fig

# --- Streamlit App Layout ---
st.title('Water Quality Data Explorer')
st.markdown("Upload your water quality station data (`station.csv`) and measurement results (`narrowresult.csv`) to explore characteristics, filter by value and date ranges, and visualize station locations and trends over time.")

st.sidebar.header('Upload Data')
station_file = st.sidebar.file_uploader("Upload station.csv", type=['csv'])
narrowresult_file = st.sidebar.file_uploader("Upload narrowresult.csv", type=['csv'])

station_df = load_data(station_file)
narrowresult_df = load_data(narrowresult_file)

if station_df.empty or narrowresult_df.empty:
    st.info("Please upload both `station.csv` and `narrowresult.csv` to proceed with the analysis.")
else:
    st.success("Data loaded successfully!")

    # Define column names (adjust these if your CSVs have different headers)
    station_id_col = 'MonitoringLocationIdentifier'
    lat_col = 'LatitudeMeasure'
    lon_col = 'LongitudeMeasure'
    station_name_col = 'MonitoringLocationName'

    char_col = 'CharacteristicName'
    value_col = 'ResultMeasureValue'
    date_col = 'ActivityStartDate'
    result_station_id_col = 'MonitoringLocationIdentifier'

    # Preprocess narrowresult_df
    narrowresult_df[date_col] = pd.to_datetime(narrowresult_df[date_col], errors='coerce')
    narrowresult_df[value_col] = pd.to_numeric(narrowresult_df[value_col], errors='coerce')
    narrowresult_df.dropna(subset=[date_col, value_col, char_col, result_station_id_col], inplace=True)

    st.sidebar.header('Filter Characteristics')

    unique_characteristics = narrowresult_df[char_col].unique().tolist()
    if not unique_characteristics:
        st.warning("No unique characteristics found in `narrowresult.csv` after initial processing. Please check your data.")
        st.stop()

    selected_characteristic = st.sidebar.selectbox(
        'Select Water Quality Characteristic', unique_characteristics
    )

    if not selected_characteristic:
        st.warning("No characteristics available for selection.")
        st.stop()

    # Filter for the selected characteristic
    char_filtered_df = narrowresult_df[narrowresult_df[char_col] == selected_characteristic].copy()

    if char_filtered_df.empty:
        st.warning(f"No data for selected characteristic: '{selected_characteristic}'. Please adjust filters.")
        st.stop()

    st.sidebar.header('Define Ranges')

    # Value Range
    min_val, max_val = float(char_filtered_df[value_col].min()), float(char_filtered_df[value_col].max())
    value_range = st.sidebar.slider(
        f'{selected_characteristic} Value Range', 
        min_value=min_val, 
        max_value=max_val, 
        value=(min_val, max_val),
        step=(max_val - min_val) / 100 if (max_val - min_val) > 0 else 0.1, # Prevent zero division
        format='%.2f'
    )

    # Date Range
    min_date_data = char_filtered_df[date_col].min().to_pydatetime()
    max_date_data = char_filtered_df[date_col].max().to_pydatetime()

    date_start, date_end = st.sidebar.date_input(
        'Date Range',
        value=(min_date_data, max_date_data),
        min_value=min_date_data,
        max_value=max_date_data
    )

    # Convert selected dates back to pandas datetime for filtering
    date_start_pd = pd.to_datetime(date_start)
    date_end_pd = pd.to_datetime(date_end)

    # Apply all filters
    final_filtered_data = char_filtered_df[
        (char_filtered_df[value_col] >= value_range[0]) &
        (char_filtered_df[value_col] <= value_range[1]) &
        (char_filtered_df[date_col] >= date_start_pd) &
        (char_filtered_df[date_col] <= date_end_pd)
    ].copy()

    # Identify stations to highlight on the map
    stations_to_highlight_ids = final_filtered_data[result_station_id_col].unique()

    # --- Display Results ---
    st.subheader('Filtered Data Summary')
    st.write(f"Characteristic: **{selected_characteristic}**")
    st.write(f"Value range selected: **{value_range[0]:.2f} - {value_range[1]:.2f}**")
    st.write(f"Date range selected: **{date_start.strftime('%Y-%m-%d')} - {date_end.strftime('%Y-%m-%d')}**")
    st.write(f"Total data points matching filters: **{len(final_filtered_data)}**")
    st.write(f"Unique stations with matching data: **{len(stations_to_highlight_ids)}**")


    # Section 1: Map
    st.subheader('Station Locations for Filtered Data')
    if not stations_to_highlight_ids.size == 0:
        station_map = generate_station_map(station_df, lat_col, lon_col, stations_to_highlight_ids)
        if station_map:
            st_folium(station_map, height=500, width='100%')
        else:
            st.info("Could not generate map. Check station data or filters.")
    else:
        st.info("No stations to display on the map with the current filters.")

    # Section 2: Trend Plot
    st.subheader(f'Trend of {selected_characteristic} over Time for Filtered Stations')
    trend_plot_fig = plot_characteristic_trend(final_filtered_data, selected_characteristic, value_col, date_col, result_station_id_col)
    if trend_plot_fig:
        st.pyplot(trend_plot_fig)
    else:
        st.info("No trend data to display with the current filters.")

```

# Discussion

Each task required us to utilize an AI tool to assist us with code creation and troubleshooting to produce a certain outcome, depending on the task. We were able to successfully carry out each task, though some proved to be easier than others. For example, in Task 3, we would have had fewer error messages within the workspace of our Streamlit app if we initially included all required libraries within our requirements.txt file in this repository. The AI tools were essential to help us work through each error message and decipher what our code was missing. Each task was a learning point to allow us to better work with AI tools to assist us with creating code in the future. Gemini proved to be a great help with our code in Google Colab, and the local AI tool within the Streamlit workspace was also very helpful. We learned how to navigate specific wording of our prompts to Gemini to be able to communicate what our specific goal was. When we were specific enough with our prompts, for example our prompt used in Table 18, Gemini was easily able to create the app we required for the task with no clarification needed. In the prompts found underneath Task 2, however, much rewording and numerous prompts were required for us to eventually create a graph with the two chosen characteristics displayed.

# Conclusion

The main takeaways from this lab are that we learned to use AI to help us code using Python functions, analyze and organize data from datasets, and use Streamlit to create an app. We realized that coding nowadays is so much easier and faster than it has been because of AI, and we feel more capable in our coding capabilities and our abilities to ask specific prompts to AI to get a desired result. 

https://bae305lab9sl.streamlit.app/