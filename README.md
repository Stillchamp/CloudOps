# CloudOps
# first ensure i have aws cli installed
<img width="1280" height="800" alt="Screen Shot 2025-09-09 at 11 20 02 PM" src="https://github.com/user-attachments/assets/2d93268e-ccd2-4b55-95e9-c92ab422e5c8" />
# using aws configure to connect my aws IAM user using access key and secret key created since i gave my IAM user adminstrator access
<img width="1280" height="800" alt="Screen Shot 2025-09-09 at 11 39 27 PM" src="https://github.com/user-attachments/assets/3cbd9604-2b9c-43e4-a9f1-4d31e24ebbef" />
<img width="1280" height="800" alt="Screen Shot 2025-09-09 at 11 39 59 PM" src="https://github.com/user-attachments/assets/2e764ca4-9565-45c8-91ac-dd31bc305d07" />
<img width="1280" height="800" alt="Screen Shot 2025-09-09 at 11 37 03 PM" src="https://github.com/user-attachments/assets/5d619d16-ade9-4264-91bf-db27b14e9e82" />
# i created i directory called cloudops and CD into it using mkdir
# and created a script file using vim and name it iam_setup.sh
<img width="1280" height="800" alt="Screen Shot 2025-09-09 at 11 55 37 PM" src="https://github.com/user-attachments/assets/ee58ad9f-f0e6-4de6-9f2e-b9d22c6ddc81" />
# inside the vim i pressed i to include the code that consists of the IAM user creation
<img width="1280" height="800" alt="Screen Shot 2025-09-09 at 11 58 45 PM" src="https://github.com/user-attachments/assets/807fa9b5-c97a-4ced-95e6-c690e454081b" />

# #!/bin/bash

# AWS IAM Manager Script for CloudOps Solutions
# This script automates the creation of IAM users, groups, and permissions

# Define IAM User Names Array
IAM_USER_NAMES=("alice" "bob" "charlie")

# Function to create IAM users
create_iam_users() {
    echo "Starting IAM user creation process..."
    echo "-------------------------------------"

    for user in "${IAM_USER_NAMES[@]}"; do
        echo "Creating IAM user: $user"
        aws iam create-user --user-name "$user"
    done

    echo "------------------------------------"
    echo "IAM user creation process completed."
    echo ""
}

# Function to create admin group and attach policy
create_admin_group() {
    echo "Creating admin group and attaching policy..."
    echo "--------------------------------------------"

    # Create the admin group
    aws iam create-group --group-name "admin"

    # Attach AdministratorAccess policy
    echo "Attaching AdministratorAccess policy..."
    aws iam attach-group-policy \
        --group-name "admin" \
        --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

    if [ $? -eq 0 ]; then
        echo "Success: AdministratorAccess policy attached"
    else
        echo "Error: Failed to attach AdministratorAccess policy"
    fi

    echo "----------------------------------"
    echo ""
}

# Function to add users to admin group
add_users_to_admin_group() {
    echo "Adding users to admin group..."
    echo "------------------------------"

    for user in "${IAM_USER_NAMES[@]}"; do
        echo "Adding $user to admin group"
        aws iam add-user-to-group \
            --user-name "$user" \
            --group-name "admin"
    done

    echo "----------------------------------------"
    echo "User group assignment process completed."
    echo ""
}

# Main execution function
main() {
    echo "=================================="
    echo " AWS IAM Management Script"
    echo "=================================="
    echo ""

    # Verify AWS CLI is installed and configured
    if ! command -v aws &> /dev/null; then
        echo "Error: AWS CLI is not installed. Please install and configure it first."
        exit 1
    fi

    # Execute the functions
    create_iam_users
    create_admin_group
    add_users_to_admin_group

    echo "=================================="
    echo " AWS IAM Management Completed"
    echo "=================================="
}

# Execute main function
main

exit 0

# function to create admin group and attached adminstratort accesss
<img width="1280" height="800" alt="Screen Shot 2025-09-10 at 12 00 20 AM" src="https://github.com/user-attachments/assets/1ca238d7-065c-494a-871f-fcc539f8f40d" />
# function to add users to the admin group 
<img width="1280" height="800" alt="Screen Shot 2025-09-10 at 12 02 07 AM" src="https://github.com/user-attachments/assets/7f794343-8cdd-4cb7-b3d3-0ae62632a523" />
# made the script excutable using chmod +x iam_setup.sh
<img width="1280" height="800" alt="Screen Shot 2025-09-10 at 12 06 36 AM" src="https://github.com/user-attachments/assets/3f636cd4-55d6-4c8d-8958-10bd61532a0e" />
# then i ran the script ./iam_setup.sh
<img width="1280" height="800" alt="Screen Shot 2025-09-10 at 12 10 55 AM" src="https://github.com/user-attachments/assets/c24f79d1-b260-4196-9f02-c16f9877044c" />
<img width="1280" height="800" alt="Screen Shot 2025-09-10 at 12 11 51 AM" src="https://github.com/user-attachments/assets/fd7532ec-14ed-40e4-8367-38d2fefab8bf" />
# users created using my terminal 
<img width="1280" height="800" alt="Screen Shot 2025-09-10 at 12 15 12 AM" src="https://github.com/user-attachments/assets/c83d6123-9282-4af9-8ff5-c7a3a0fb4512" />

