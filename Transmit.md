## 1. Make binary to transmit

This will be the file that will be transmitted raw through the modem.

- 16 bit/sample
- 250 kS/s
- little-endian


Now it's configured:

- 846848 samples
- 1693696 file length
- 17350 VEMCO ID

**LabVIEW vi**

- [vi File](https://github.com/gbatet/USBL4TAGS/blob/main/USBL/TX/Generacion.vi)

<img src="https://github.com/user-attachments/assets/6b7d19ca-522a-402b-922c-8de4b0f28e42" width="500px">

## 2. Binary file

The script can be found at:

```
usr/local/bin/sdmsh/examples/17350vemco.bin
```

- [Binary file](https://github.com/gbatet/USBL4TAGS/blob/main/USBL/TX/17350vemco.bin)

## 3. TX script

TX script will configure the modem into transmission mode and tell which raw file to transmit.

- [TX Script](https://github.com/gbatet/USBL4TAGS/blob/main/USBL/TX/tx.script)

## 4. C script

This C script will call the TX script given the condition:

- Transmit the file every 10 seconds

Can be found at:

```
/etc/init.d/hello.c
```

- [C script](https://github.com/gbatet/USBL4TAGS/blob/main/USBL/TX/hello.c)

## 5. Compile

Compile in the same folder:
```
gcc -g hello.c -o GIVEN-NAME
```

Already compiled file for "hello.c":

```
/etc/init.d/hello2
```
- [TX - C script compiled file](https://github.com/gbatet/USBL4TAGS/blob/main/USBL/TX/hello2)

## 6. Crontab

Crontab is used to launch the script at reboot

Using the command:

```
crontab -e
```

Add:
```
@reboot /etc/init.d/hello2
```