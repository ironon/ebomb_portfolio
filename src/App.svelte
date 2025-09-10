<script lang="ts">
    import { Terminal } from '@xterm/xterm';
    import "@xterm/xterm/css/xterm.css";
    import { onMount } from 'svelte';
    import { FitAddon } from '@xterm/addon-fit';
    import log from "./assets/log.txt?raw"
    import { parse } from 'svelte/compiler';
    let filesystem = [
        {"name": "secret.txt", "text": "you weren't supposed to find this"}
    ]
    onMount(() => {
       

        const term = new Terminal({
             cursorBlink: true,       // blinking cursor
            rows: 20,
            cols: 80,
            fontFamily: 'monospace'
        });
        const fitAddon = new FitAddon();
        term.loadAddon(fitAddon);
        //@ts-ignore why do i bother
        term.open(document.getElementById('terminal'));

                // Fit the terminal to its container
        fitAddon.fit();
      
        // You may also want to re-fit when the window or container resizes
        window.addEventListener('resize', () => {
            fitAddon.fit();
        });
        let moveOn = () => {
        setTimeout(() => {
            let disclaimer = "Portfolio Shell\nCopyright (c) 2025 ebomb07. All rights reserved.\n\nA new version of PortfolioShell is available (v4.21). Please visit https://ebomb07.github.io for the latest version.\n"
            disclaimer.split('\n').forEach(line => {
                term.writeln(line);
            });
        })
        setTimeout(() => {
            var welcomestr = 
`
\x1B[1;34m╭───────────╮\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m user   \x1B[0m │ \x1B[1;33mebomb07\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m󰇅 hname  \x1B[0m │ \x1B[1;37mkali\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m󰅐 uptime \x1B[0m │ \x1B[1;32m0 mins\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m distro \x1B[0m │ \x1B[1;31mKali GNU/Linux Rolling\x1B[0m \x1B[37mx86_64\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m kernel \x1B[0m │ \x1B[1;38mLinux 6.12.25-amd64\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m wm     \x1B[0m │ \x1B[1;34mKWin (X11)\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m󰇄 desktop\x1B[0m │ \x1B[1;33mKDE Plasma 6.3.4\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m term   \x1B[0m │ \x1B[1;38mkonsole 25.4.0\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m shell  \x1B[0m │ \x1B[1;33mzsh 5.9\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m󰍛 cpu    \x1B[0m │ \x1B[1;31m12th Gen Intel(R) Core(TM) i7-1260P (8+8) @ 4.70 GHz\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m󰉉 disk   \x1B[0m │ \x1B[1;37m26.18 GiB / 72.94 GiB (36%) - ext4\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m memory \x1B[0m │ \x1B[1;34m3.18 GiB / 15.34 GiB (21%)\x1B[0m
\x1B[1;34m├───────────┤\x1B[0m
\x1B[1;34m│\x1B[0m \x1B[1;36m colors \x1B[0m │ \x1B[31m●\x1B[0m \x1B[32m●\x1B[0m \x1B[33m●\x1B[0m \x1B[34m●\x1B[0m \x1B[35m●\x1B[0m \x1B[36m●\x1B[0m \x1B[37m●\x1B[0m \x1B[90m●\x1B[0m
\x1B[1;34m╰───────────╯\x1B[0m
`
        welcomestr.split('\n').forEach(line => {
            term.writeln(line);
        });
        }, 800)
 
        setTimeout(() => {
            term.write('Welcome to \x1B[1;34mPortfolio-OS!\x1B[0m Type \x1B[1;34mhelp\x1B[0m to get started!');  // initial prompt
        }, 1000);
        setTimeout(() => {
            term.write('\r\n\x1B[1;34m$ \x1B[0m');  // initial prompt
        }, 2000);


          let prompt = '\x1B[1;34m$ \x1B[0m';
let input = '';

term.write(prompt);

term.onKey(e => {
    const ev = e.domEvent;
    const printable = !ev.altKey && !ev.ctrlKey && !ev.metaKey;

    if (ev.key === "Enter") {
        term.write('\r\n'); // move to next line
        var output = parsedCommand(input, term);
        
 
        if (output) {
            output.split('\n').forEach(line => {
                term.writeln(line);
            });
        }
        term.write('\r\n' + prompt);  // new prompt on Enter
        input = ''; // reset input buffer
    } else if (ev.key === "Backspace") {
        if (input.length > 0) {     // only delete if there's input after the prompt
            input = input.slice(0, -1);
            term.write('\b \b');
        }
    } else if (printable) {
        input += e.key;
        term.write(e.key);
    }
});
        }

        // let logg = log.split('\n');
        function printLogLine() {
            length = log.length;
            let NUM_SPLITS = 30; // number of times to randomly pause printing
            let split_locations = [];
            for (let i = 0; i < NUM_SPLITS; i++) {
                split_locations.push(Math.floor(Math.random() * length));
            }
            split_locations.sort((a, b) => a - b);
            let current_split = 0;
            let i = 0;
            function printNextSplit(){
                if (i >= length) {
                    term.clear();
                    moveOn();
                    return;
                }
                let next_split = split_locations[current_split] || length;
                let chunk = log.slice(i, next_split);
                term.write(chunk);
                i = next_split;
                current_split++;
                let delay = Math.random() * 100; // random delay between 0 and
                setTimeout(printNextSplit, delay);

            
            }
            printNextSplit()
        }
        printLogLine();
    });

function parsedCommand(cmd: string, term: Terminal): string {
    cmd = cmd.trim();
    if (cmd === "help") {
        return `Available commands:
help - Show this help message
clear - Clear the terminal
about - Information about this portfolio
projects - List of projects
contact - Contact information`
;
    }
    else if (cmd === "clear") {
        term.clear();
        return '';
    }
    else if (cmd === "about") {
        return `This is the portfolio of ebomb07, showcasing projects and skills in programming, web development, and more. Placeholder placeholder placeholder blah blah blah`;
    }
    else if (cmd === "projects") {
        return `Projects: This is where you'd put all the projects! yippie! porjects!`
    }
    else if (cmd === "contact") {
        return `Contact Information:
Email: bebombobenson@bebom.com
Phone: (123) 456-7890
LinkedIn: linkedin.com/in/ebomb07
GitHub: github.com/ebomb07`;

    }
    else if (cmd === "ls" || cmd === "dir") {
        return filesystem.map(file => file.name).join('\n');
    }
    else if (cmd.startsWith("cat ")) {
        let filename = cmd.slice(4).trim();
        let file = filesystem.find(f => f.name === filename);
        if (file) {
            return file.text;
        } else {
            return `cat: ${filename}: No such file`;
        }
    }
    else if (cmd.startsWith("echo ")) {
        return cmd.slice(5).trim();
    }
    else if (cmd.startsWith("sudo ")) {
        return `Permission denied: unable to run '${cmd}' as root. Nice try!`;
    }
    else if (cmd.startsWith("nano ") || cmd.startsWith("vim ") || cmd.startsWith("vi ")) {
        return `Error: '${cmd.split(' ')[0]}' is not available in this terminal.`;
    }
    else if (cmd.length === 0) {
        return '';
    }
    else {
        return `bash: ${cmd}: command not found. Type 'help' for a list of available commands.`;
    }
}
    
</script>


<div id="terminal">

</div>

