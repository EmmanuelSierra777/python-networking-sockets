import socket
import sys

def main():
    host = "127.0.0.1"
    port = 9999

    try:
        print("Creating socket...")
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        print("Socket created successfully.")

    except socket.error as e:
        print("Error creating socket:", e)
        sys.exit(1)

    try:
        print("Connecting to server...")
        s.settimeout(5)
        s.connect((host, port))
        print("Connection successful.")

    except socket.timeout:
        print("Error: connection timed out.")

    except socket.error as e:
        print("Connection error:", e)

    finally:
        s.close()
        print("Socket closed.")


if __name__ == "__main__":
    main()