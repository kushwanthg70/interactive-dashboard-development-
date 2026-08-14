# interactive-dashboard-development-
import streamlit as st
import pandas as pd
import plotly.express as px
import numpy as np

# ============================================================
# PAGE CONFIGURATION
# ============================================================

st.set_page_config(
    page_title="Interactive Business Dashboard",
    page_icon="📊",
    layout="wide",
    initial_sidebar_state="expanded"
)

# ============================================================
# CUSTOM CSS
# ============================================================

st.markdown("""
<style>

.main {
    padding-top: 1rem;
}

.dashboard-title {
    font-size: 38px;
    font-weight: 700;
    text-align: center;
    margin-bottom: 5px;
}

.dashboard-subtitle {
    text-align: center;
    font-size: 18px;
    margin-bottom: 30px;
}

.kpi-card {
    padding: 20px;
    border-radius: 15px;
    border: 1px solid #dddddd;
    text-align: center;
    background-color: #ffffff;
    box-shadow: 0px 2px 8px rgba(0,0,0,0.08);
}

.kpi-title {
    font-size: 16px;
    font-weight: 600;
}

.kpi-value {
    font-size: 30px;
    font-weight: 700;
    margin-top: 8px;
}

.section-title {
    font-size: 24px;
    font-weight: 700;
    margin-top: 25px;
    margin-bottom: 10px;
}

</style>
""", unsafe_allow_html=True)


# ============================================================
# TITLE
# ============================================================

st.markdown(
    '<div class="dashboard-title">📊 Interactive Business Intelligence Dashboard</div>',
    unsafe_allow_html=True
)

st.markdown(
    '<div class="dashboard-subtitle">Revenue, Users, Churn and Category Performance Analysis</div>',
    unsafe_allow_html=True
)


# ============================================================
# SAMPLE DATA GENERATOR
# ============================================================

def create_sample_data():

    np.random.seed(42)

    n = 500

    dates = pd.date_range(
        start="2026-01-01",
        end="2026-12-31",
        periods=n
    )

    regions = [
        "North",
        "South",
        "East",
        "West"
    ]

    categories = [
        "Electronics",
        "Clothing",
        "Furniture",
        "Food"
    ]

    data = pd.DataFrame({
        "Date": dates,
        "Region": np.random.choice(regions, n),
        "Category": np.random.choice(categories, n),
        "Revenue": np.random.randint(500, 15000, n),
        "User_ID": np.random.randint(1001, 1300, n),
        "Churned": np.random.choice(
            [0, 1],
            n,
            p=[0.94, 0.06]
        )
    })

    return data


# ============================================================
# SIDEBAR
# ============================================================

st.sidebar.title("⚙️ Dashboard Controls")

st.sidebar.markdown("### Upload Dataset")

uploaded_file = st.sidebar.file_uploader(
    "Upload CSV file",
    type=["csv"]
)


# ============================================================
# LOAD DATA
# ============================================================

if uploaded_file is not None:

    try:
        df = pd.read_csv(uploaded_file)

        st.sidebar.success("Dataset uploaded successfully!")

    except Exception as e:

        st.error(f"Error reading the file: {e}")

        st.stop()

else:

    df = create_sample_data()

    st.sidebar.info(
        "No CSV uploaded. Sample business data is being used."
    )


# ============================================================
# DATA CLEANING
# ============================================================

# Remove extra spaces from column names

df.columns = df.columns.str.strip()


# ------------------------------------------------------------
# Check required columns
# ------------------------------------------------------------

required_columns = [
    "Date",
    "Region",
    "Category",
    "Revenue",
    "User_ID",
    "Churned"
]


# If uploaded data does not contain required columns,
# show the required format.

missing_columns = [
    col for col in required_columns
    if col not in df.columns
]

if missing_columns:

    st.warning(
        "Your uploaded dataset does not contain the required columns."
    )

    st.write("Required columns:")

    for col in required_columns:
        st.write(f"- {col}")

    st.write("Columns missing from your file:")

    for col in missing_columns:
        st.write(f"- {col}")

    st.stop()


# ============================================================
# CONVERT DATA TYPES
# ============================================================

df["Date"] = pd.to_datetime(
    df["Date"],
    errors="coerce"
)

df["Revenue"] = pd.to_numeric(
    df["Revenue"],
    errors="coerce"
)

df["Churned"] = pd.to_numeric(
    df["Churned"],
    errors="coerce"
)

# Remove invalid rows

df = df.dropna(
    subset=[
        "Date",
        "Revenue",
        "Region",
        "Category",
        "User_ID"
    ]
)


# ============================================================
# SIDEBAR FILTERS
# ============================================================

st.sidebar.markdown("---")

st.sidebar.subheader("🔎 Filters")


# ------------------------------------------------------------
# Date Range
# ------------------------------------------------------------

min_date = df["Date"].min().date()
max_date = df["Date"].max().date()

date_range = st.sidebar.date_input(
    "Date Range",
    value=(min_date, max_date),
    min_value=min_date,
    max_value=max_date
)


# Handle date range

if isinstance(date_range, tuple) and len(date_range) == 2:

    start_date = pd.to_datetime(date_range[0])
    end_date = pd.to_datetime(date_range[1])

else:

    start_date = pd.to_datetime(min_date)
    end_date = pd.to_datetime(max_date)


# ------------------------------------------------------------
# Region Filter
# ------------------------------------------------------------

region_options = sorted(
    df["Region"].dropna().unique().tolist()
)

selected_regions = st.sidebar.multiselect(
    "Region",
    options=region_options,
    default=region_options
)


# ------------------------------------------------------------
# Category Filter
# ------------------------------------------------------------

category_options = sorted(
    df["Category"].dropna().unique().tolist()
)

selected_categories = st.sidebar.multiselect(
    "Category",
    options=category_options,
    default=category_options
)


# ============================================================
# FILTER DATA
# ============================================================

filtered_df = df[
    (df["Date"] >= start_date) &
    (df["Date"] <= end_date) &
    (df["Region"].isin(selected_regions)) &
    (df["Category"].isin(selected_categories))
].copy()


# ============================================================
# CHECK FILTER RESULT
# ============================================================

if filtered_df.empty:

    st.warning(
        "No data available for the selected filters."
    )

    st.stop()


# ============================================================
# KPI CALCULATIONS
# ============================================================


# ------------------------------------------------------------
# 1. TOTAL REVENUE
# ------------------------------------------------------------

total_revenue = filtered_df["Revenue"].sum()


# ------------------------------------------------------------
# 2. ACTIVE USERS
# ------------------------------------------------------------

active_users = filtered_df["User_ID"].nunique()


# ------------------------------------------------------------
# 3. CHURN %
# ------------------------------------------------------------

total_users = filtered_df["User_ID"].nunique()

churned_users = filtered_df.loc[
    filtered_df["Churned"] == 1,
    "User_ID"
].nunique()

if total_users > 0:

    churn_rate = (
        churned_users / total_users
    ) * 100

else:

    churn_rate = 0


# ------------------------------------------------------------
# 4. AVERAGE TICKET SIZE
# ------------------------------------------------------------

number_of_transactions = len(filtered_df)

if number_of_transactions > 0:

    avg_ticket_size = (
        total_revenue /
        number_of_transactions
    )

else:

    avg_ticket_size = 0


# ============================================================
# KPI DISPLAY
# ============================================================

st.markdown(
    '<div class="section-title">📌 Key Performance Indicators</div>',
    unsafe_allow_html=True
)

col1, col2, col3, col4 = st.columns(4)


with col1:

    st.markdown(
        f"""
        <div class="kpi-card">
            <div class="kpi-title">💰 Total Revenue</div>
            <div class="kpi-value">₹{total_revenue:,.0f}</div>
        </div>
        """,
        unsafe_allow_html=True
    )


with col2:

    st.markdown(
        f"""
        <div class="kpi-card">
            <div class="kpi-title">👥 Active Users</div>
            <div class="kpi-value">{active_users:,}</div>
        </div>
        """,
        unsafe_allow_html=True
    )


with col3:

    st.markdown(
        f"""
        <div class="kpi-card">
            <div class="kpi-title">📉 Churn Rate</div>
            <div class="kpi-value">{churn_rate:.2f}%</div>
        </div>
        """,
        unsafe_allow_html=True
    )


with col4:

    st.markdown(
        f"""
        <div class="kpi-card">
            <div class="kpi-title">🎫 Avg Ticket Size</div>
            <div class="kpi-value">₹{avg_ticket_size:,.2f}</div>
        </div>
        """,
        unsafe_allow_html=True
    )


# ============================================================
# REVENUE TREND
# ============================================================

st.markdown(
    '<div class="section-title">📈 Revenue Trend</div>',
    unsafe_allow_html=True
)


daily_revenue = (
    filtered_df
    .groupby("Date", as_index=False)["Revenue"]
    .sum()
    .sort_values("Date")
)


fig_revenue = px.line(
    daily_revenue,
    x="Date",
    y="Revenue",
    markers=True,
    title="Revenue Over Time"
)

fig_revenue.update_layout(
    xaxis_title="Date",
    yaxis_title="Revenue",
    hovermode="x unified"
)

st.plotly_chart(
    fig_revenue,
    use_container_width=True
)


# ============================================================
# REGION AND CATEGORY CHARTS
# ============================================================

col1, col2 = st.columns(2)


# ============================================================
# REVENUE BY REGION
# ============================================================

with col1:

    region_revenue = (
        filtered_df
        .groupby("Region", as_index=False)["Revenue"]
        .sum()
        .sort_values(
            "Revenue",
            ascending=False
        )
    )

    fig_region = px.bar(
        region_revenue,
        x="Region",
        y="Revenue",
        title="Revenue by Region