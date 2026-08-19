import socket

def main():
    # Crear un socket TCP/IPv4
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    print("Default socket timeout:", s.gettimeout())

    # Establecer timeout de 100 segundos
    s.settimeout(100.0)

    print("Current socket timeout:", s.gettimeout())

    # Desactivar el timeout
    s.settimeout(None)

    print("Timeout after disabling:", s.gettimeout())

    s.close()


if __name__ == "__main__":
    main()