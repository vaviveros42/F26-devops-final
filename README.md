Docker

Build the image:
docker build -t url-shortener .

Run the container:
docker run -d -p 3000:3000 --name url-shortener url-shortener


Ansible Requirements

Install the Docker role:
ansible-galaxy install geerlingguy.docker

Install the Docker collection:
ansible-galaxy collection install community.docker


Deployment

Run:
ansible-playbook -i inventory.ini deploy.yml


Verification

Test 1
curl -i http://localhost:3000/

Test 2
curl -i -X POST http://localhost:3000/api/shorten \
-H 'Content-Type: application/json' \
-d '{"url":"https://example.com"}'

Test 3
Run Test 2 again and verify the same short URL is returned.

Test 4
curl -i http://localhost:3000/<identifier>
Verify a 302 Found response redirects to the original URL.


Test 5
curl -i -X POST http://localhost:3000/api/shorten \
-H 'Content-Type: application/json' \
-d '{"url":"not-a-url"}'
Verify a 400 Bad Request response.

LLM Usage
Microsoft Copilot was used to assist with:

Dockerfile implementation
Ansible troubleshooting
GitHub repository configuration
Debugging Docker build issues

Alot of the debugging process was of my own fault, Ai seemed to inly point out my lack of attention being that i was trying to commit to a repo that i didnt own that being the original repo link
the main bug was also seeing that i couldnt verify who i was with password auth for github and i used a ssh key for it to gain access to my vm and it worked flawlessly at the end. originally i was going to use a Pal key however that seemed to backfire, and the SSH key worked first try and then i just moved along with that.


Claude was used also, however made no sense and did not elaborate what the code did so the user (me)didn't really understand what was happening

side note: this wasnt difficult also because i used ai but i made this more difficult on myself than it had to be.
