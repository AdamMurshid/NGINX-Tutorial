FROM node:18

# Set the working directory in the container
WORKDIR /usr/src/app

# Copy package.json and package-lock.json files
COPY package*.json ./

RUN npm config set strict-ssl false \
	&& npm install

# Copy the application source code  
COPY . .

# Expose the port the app runs on
EXPOSE 7777

# Command to run the application
CMD ["npm","run", "start"]