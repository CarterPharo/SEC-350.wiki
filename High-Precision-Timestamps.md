in order to create high precision timestamps you have to go into the rsyslog.conf file wherever it is stored and comment out the line that tells it to not take high precision timestamps, that line looks like this on xubuntu
<img width="848" height="116" alt="image" src="https://github.com/user-attachments/assets/0cd6f041-1a34-4cc6-8dd4-3e517246b07c" />
and like this on rocky
<img width="913" height="74" alt="image" src="https://github.com/user-attachments/assets/17e7cf45-81b8-4b34-8070-1caa62201bd3" />
