```mermaid
sequenceDiagram
    participant User
    participant CadastroInicial
    participant ImagePicker
    participant Toast
    participant DeviceEventEmitter
    participant Navigation

    User ->> CadastroInicial: handleChange()
    User ->> CadastroInicial: handleSendData()
    CadastroInicial ->> CadastroInicial: setErro()
    CadastroInicial ->> Toast: show()
    CadastroInicial ->> DeviceEventEmitter: emit()
    CadastroInicial ->> Navigation: setPrimeiraInicializacao(false)
    User ->> CadastroInicial: pickImage()
    CadastroInicial ->> ImagePicker: launchImageLibraryAsync()
    User ->> CadastroInicial: useTheme()
    CadastroInicial ->> CadastroInicial: toggleTheme()

```