<html>
<body>
<!--StartFragment--><p><span>a <strong>starter codebase</strong> for your hybrid ML pipeline using your <strong>Turing Pi 2.5</strong> and <strong>ADLINK Pocket AI</strong> setup. This includes real-world examples from trusted sources like <strong>Jeff Geerling</strong>, <strong>gjrtimmer</strong>, and the <strong>Ansible community</strong>.</span></p><div></div><h2>🧪 Sample Codebase: Hybrid ML Pipeline with Ansible + Docker</h2><h3>📁 Project Structure</h3><div><div><span></span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre>

<code>ml-pipeline/
├── ansible/
│   ├── playbooks/
│   │   ├── install_docker.yml
│   │   ├── deploy_ml_container.yml
│   │   └── train_model.yml
│   ├── roles/
│   │   └── docker/
│   │       └── tasks/
│   │           └── main.yml
│   └── inventory/
│       └── cluster.ini
├── docker/
│   ├── Dockerfile
│   └── requirements.txt
├── models/
│   └── lstm_forecast.py
└── data/
    └── sewer_flows.csv
</code></pre></div></div></div><div></div><h3>🧰 Key Components</h3><h4>1️⃣ <strong>Ansible Inventory (</strong><code>cluster.ini</code><strong>)</strong></h4><div><div><span>ini</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span><span>[turingpi]</span></span><span>
</span><span>192.168.1.101 </span><span><span>ansible_user</span></span><span>=pi

</span><span><span>[pocket_ai]</span></span><span>
</span><span>localhost </span><span><span>ansible_connection</span></span><span>=local
</span></code></pre></div></div></div><h4>2️⃣ <strong>Install Docker on Turing Pi (</strong><code>install_docker.yml</code><strong>)</strong></h4><div><div><span>yaml</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span><span>-</span></span><span> </span><span><span>name:</span></span><span> </span><span><span>Install</span></span><span> </span><span><span>Docker</span></span><span> </span><span><span>on</span></span><span> </span><span><span>Turing</span></span><span> </span><span><span>Pi</span></span><span> </span><span><span>nodes</span></span><span>
  </span><span><span>hosts:</span></span><span> </span><span><span>turingpi</span></span><span>
  </span><span><span>become:</span></span><span> </span><span><span>true</span></span><span>
  </span><span><span>tasks:</span></span><span>
    </span><span><span>-</span></span><span> </span><span><span>name:</span></span><span> </span><span><span>Install</span></span><span> </span><span><span>Docker</span></span><span>
      </span><span><span>ansible.builtin.include_role:</span></span><span>
        </span><span><span>name:</span></span><span> </span><span><span>geerlingguy.docker</span></span><span>
</span></code></pre></div></div></div><blockquote><p><span>Uses Jeff Geerling’s Docker role</span></p></blockquote><h4>3️⃣ <strong>Deploy ML Container (</strong><code>deploy_ml_conta[&amp;#95;{{{CITATION{{{&amp;#95;1{](https://github.com/geerlingguy/ansible-role-docker)iner.yml</code><strong>)</strong></h4><div><div><span>yaml</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span><span>-</span></span><span> </span><span><span>name:</span></span><span> </span><span><span>Deploy</span></span><span> </span><span><span>ML</span></span><span> </span><span><span>container</span></span><span> </span><span><span>on</span></span><span> </span><span><span>Turing</span></span><span> </span><span><span>Pi</span></span><span>
  </span><span><span>hosts:</span></span><span> </span><span><span>turingpi</span></span><span>
  </span><span><span>become:</span></span><span> </span><span><span>true</span></span><span>
  </span><span><span>tasks:</span></span><span>
    </span><span><span>-</span></span><span> </span><span><span>name:</span></span><span> </span><span><span>Pull</span></span><span> </span><span><span>ML</span></span><span> </span><span><span>image</span></span><span>
      </span><span><span>community.docker.docker_image:</span></span><span>
        </span><span><span>name:</span></span><span> </span><span><span>ml-pipeline</span></span><span>
        </span><span><span>source:</span></span><span> </span><span><span>build</span></span><span>
        </span><span><span>build:</span></span><span>
          </span><span><span>path:</span></span><span> </span><span><span>../docker</span></span><span>

    </span><span><span>-</span></span><span> </span><span><span>name:</span></span><span> </span><span><span>Run</span></span><span> </span><span><span>container</span></span><span>
      </span><span><span>community.docker.docker_container:</span></span><span>
        </span><span><span>name:</span></span><span> </span><span><span>ml_forecaster</span></span><span>
        </span><span><span>image:</span></span><span> </span><span><span>ml-pipeline</span></span><span>
        </span><span><span>state:</span></span><span> </span><span><span>started</span></span><span>
        </span><span><span>ports:</span></span><span>
          </span><span><span>-</span></span><span> </span><span><span>"5000:5000"</span></span><span>
</span></code></pre></div></div></div><blockquote><p><span>Uses <button type="button" data-url="https://community.docker">community.docker </button> collection</span></p></blockquote><h4>4️⃣ <strong>Dockerfile for ML Model</strong></h4><div><div><span>Dockerfile</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code>FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "models/lstm_forecast.py"]
</code></pre></div></div></div><h4>5️⃣ <strong>LSTM Model Script (</strong><code>lstm_forecast.py</code><strong>)</strong></h4><div><div><span>python</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span><span>import</span></span><span> </span><span>pandas </span><span><span>as</span></span><span> </span><span>pd
</span><span><span>from</span></span><span> </span><span>tensorflow.keras.models </span><span><span>import</span></span><span> </span><span>Sequential
</span><span><span>from</span></span><span> </span><span>tensorflow.keras.layers </span><span><span>import</span></span><span> </span><span>LSTM, </span><span>Dense

</span><span><span># Load and preprocess data</span></span><span>
</span><span>df </span><span>= </span><span>pd.read_csv(</span><span><span>'data/sewer_flows.csv'</span></span><span>)
</span><span><span># [Insert preprocessing logic here]</span></span><span>

</span><span><span># Define model</span></span><span>
</span><span>model </span><span>= </span><span>Sequential()
</span><span>model.add(LSTM(</span><span><span>50</span></span><span>, </span><span>activation=</span><span><span>'relu'</span></span><span>, </span><span>input_shape=(n_steps, </span><span>n_features)))
</span><span>model.add(Dense(</span><span><span>1</span></span><span>))
</span><span>model.</span><span><span>compile</span></span><span>(optimizer=</span><span><span>'adam'</span></span><span>, </span><span>loss=</span><span><span>'mse'</span></span><span>)

</span><span><span># Train model</span></span><span>
</span><span>model.fit(X, </span><span>y, </span><span>epochs=</span><span><span>200</span></span><span>, </span><span>verbose=</span><span><span>0</span></span><span>)
</span></code></pre></div></div></div><div></div><h2>📚 Learning Resources</h2><div><div>
Source | Description
-- | --
Jeff Geerling’s Ansible for DevOps | Full of Docker + Ansible examples
gjrtimmer/ansible-playground-docker | Minimal Ansible + Docker playground
LinuxBuz Docker + Ansible Guide | Step-by-step Docker container creation
Ansible Docker Collection Docs | Official module documentation

[1github.com](https://github.com/geerlingguy/ansible-role-docker)

[2docs.ansible.com](https://docs.ansible.com/ansible/latest/collections/community/docker/index.html)
https://docs.ansible.com/ansible/latest/collections/community/docker/index.html

[3github.com](https://github.com/geerlingguy/ansible-for-devops)

[4github.com](https://github.com/gjrtimmer/ansible-playground-docker)

[5linuxbuz.com](https://linuxbuz.com/devops/how-to-create-docker-containers-with-ansible)

<!--EndFragment-->
</body>
</html>