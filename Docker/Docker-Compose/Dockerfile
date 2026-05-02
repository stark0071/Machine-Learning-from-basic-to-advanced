# Use a lightweight Python image
FROM python:3.9-alpine

# Set the working directory
WORKDIR /code

# Set environment variables 
ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0

# Copy requirements and install them
COPY . .
RUN pip install -r requirements.txt

# Expose the port the app runs on
EXPOSE 5000

# Run the app
CMD ["flask", "run"]