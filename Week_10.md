# Week 10 Notes

This Week:

- The Internet
- HTML
- Algorithms

## The Internet

Given how basic Tim's notes are, I suspect you're not going to get anything on this in the exam but here's a quick rundown anyway.

Not long after the invention of computers-with-monitors (prior to this they ran punch-card programs which made interfacing 2 machines difficult), people figured it'd be cool if you could connect them and have them communicate. The US Military jumped on this and figured having machines talking could rapidly improve communications and control between nodes. Phone communication is great, but text is even better, and computer code is better again.

Time passed and eventually a bunch of people had small networks of computers connected. By the 80s, connecting the networks became the new problem to solve, and robustly sending data. Eventually, we solved that problem with TCP/IP over phone lines. Now everyone could connect so long as they had a box to turn computer noise from the phone lines into meaningful data (ie a modem).

In the 90s, Tim Berners-Lee invented the HTML language, and with it, the World Wide Web. Every computer could install a browser to speak the same internet language, and render content nicely. Now you sort of know the rest.

### Machine Addresses

Each machine on the internet has a (vaguely) unique address called an IP address, it helps data be routed between your machine and a server somewhere. 

IPv4, the older, more readable version of the IP address, has 4 "Octets" (or 8 bit numbers, ie 0-255) in it, and it looks vaguely like this: 192.168.1.1. Astute number-users have probably already seen that this address type doesn't have enough spaces for every device on the planet, especially with every fridge, coffee machine and roomba being net-enabled now, so we've come up with a number of clever workarounds to get more addresses inside the narrow IPv4 space. One of which is that in the public sphere, each Network has a unique IPv4 address, and then we use tricks like Route Tables to route data inside networks. It's not super complicated, but way out of scope for this course.

IPv6, the more modern standard, uses addresses that are 128 bits long (vs 32 bits in IPv4), which theoretically can support hundreds of trillions of trillions of addresses. It's slowly picking up adoption, but it is a slow process to reconfigure every network in the world so, y'know.

Within a network, specific devices are generally given addresses by a router, either dynamically when they join, or statically, which is more work to set up.

### Hostnames

No one has the memory capacity to remember IP addresses, so we found a way to associate IPs with words. eg: google.com.

The tool for this is called DNS, or Domain Name Services. It's the failure point of basically any IT problem, but it's kinda neat.

Essentially, there's an order to any hostname, and the basic premise is that your router or computer has a list somewhere of DNS addresses to try out. If you go to a website that it knows, the router will shoot your request straight there, but if it fails, or it doesn't know the website, it queries another Domain Name Server for that website, starting at the biggest one.

For example, if my computer didn't know where `cis.unimelb.edu.au` was, and the router didn't either, it would send a DNS request to the main .au DNS server, which would tell you where the .edu DNS server was, which you then query, which would tell you where the .unimelb server was, which you'd query, which would tell you where the cis server was. **Note:** DNS servers don't serve web content, just other addresses.

Obviously, all of these require that the hostname be registered somewhere, which is why it's a pain to register a website without Squarespace or AWS unless you know what you're doing.

### Ports

So one computer can do many things, and as such, could potentially run many servers or clients.

Foe example, one computer can run a mail client, a web browser, and League Of Legends all at the same time, and get traffic from  multiple sources for each of these applications all at once.

Ports are the method with which traffic is routed to the correct application, ie so LOL doesn't try to render facebook.com or something dumb like that.

The first couple of thousand ports are considered "well known", and so most servers are configured to listen on those ports for requests and serve them back on other well known ports.

Ports are great because the alternative is trying to send data back to process IDs which are non-standard and ever changing from OS to OS. Not fun really.

### URLs/URIs

Basically, they're how things are addressed on the web. The schema:

```
<scheme or protocol>://<Hostname or IP>:<Port>/<Path on target system>
```

- **scheme** = the “protocol” for accessing the file, like https, mms, sftp, etc
- **hostname** = the device the file lives on, like google.com or 192.168.1.1
- **port** = access port (optional) - required if a non-standard port is used
- **path** = where the file lives on the device - Configured by the web server but generally it's just a folder path

## HTML

HyperText Markup Language is ~~an abomination~~ the standard way of writing formatted text on the internet. The basic premise is you "Mark Up" sections of text with different tags, like `<h1></h1>` for "largest heading" or `<p></p>` for "paragraph", and then a reader application like Google Chrome can then read the document and apply some kind of rendering to the document so it isn't just plain text anymore.

Early web browsers weren't very interested in supporting the entire HTML spec at once before release, and were very happy to render badly-formatted HTML, so it has a reputation of being not very strict.

Nowadays, support for standard rendering tools like the HTML spec, javascript, CSS and even Web Assembly are fairly interchangable, the only real difference is the stability and extended featureset between browsers like add-ons and support for shit like ActiveX. It's not very common to find websites written in the last 5-10 years that aren't cross-browser compatible anymore, unless they're dumb internal company sites that no one wants to touch with a 100 foot pole.

EXCEPT somehow Foxtel specced up the only website I know of that only supports Google Chrome. Why? No goddamn clue.

## Algorithms

### What are they?

A set of steps to solve a problem. Can be as simple as working out how to merge 2 lists or groups or pick a number out of a hat. The usual go-to algorithm for Comp10001 is Euclid's Greatest Common Denominator algorithm which I've forgotten.

In short: They're science, and they're the bread-and-butter of a CS Student.

### What are they not?

Fucking Magic.

Each step in an algorithm is well-defined, though potentially not simple, and these steps let us take measurements on the algorithm as a whole.

Just putting "the algorithm" into some nefarious blame-game isn't very good science, is it?

### What do we use them for?

To solve problems, and make rational choices based on the measurements we make about algorithms.

For example, some algorithms are super fast, but very difficult to implement. Some are much more memory-hungry than others, and some require a lot of development setup that your team might not have time to dedicate to improving performance by a factor of 5 or whatever.

Sometimes, you just write them for the clout.

### Families

- Generate-And-Test (Brute Force)

Does what it says on the tin. If your problem has 1 or more solutions, all you have to do is generate all the possible solutions and test them all. No one said algorithms had to be efficient, we just want to use efficient ones.

Example: Metasploit and the password cracking attacks like Dictionary Attacks (google them)

- Divide and Conquer

Split your problem space into smaller problem spaces. This is a good method to university actually - tackle each problem one small section at a time.

Examples: Quick Sort, Binary Search, Merge Sort. Most recursive algorithms.

- Simulation

Using multiple datasets to determine the outcomes of a situation. This is how most scientific models are used to predict stuff.

• Weather forecasting
• Movement of planets
• Prediction of share markets

There's a lot of money in Simulation just FYI. It's how computers got off the ground - simulating artillery projections instead of making the womenfolk do it in the 150-odd years between artillery and electronic computers.

- Heuristic Search

Looking for a cheap solution that works in most cases but isn't proven to be 100% reliable. Most AI research is in this field.

Examples: Road map directions, Machine Learning, Recognisers. 

Specific Examples: Deep Blue, the Chess AI program from the 90s, used a Search Algorithm to find the path to the "optimal" board condition based on the current board condition. (Optimal being, it won).