### DOC LINKS for resources:
* [expo: linking](https://docs.expo.io/versions/latest/workflow/linking/)
* [react-native-qrcode](https://www.npmjs.com/package/react-native-qrcode) -possible substitute for existing in app 3819 download / week
  * **code example:**
```
'use strict';
 
import React, { Component } from 'react'
import QRCode from 'react-native-qrcode';
 
import {
    AppRegistry,
    StyleSheet,
    View,
    TextInput
} from 'react-native';
 
class HelloWorld extends Component {
  state = {
    text: 'http://facebook.github.io/react-native/',
  };
 
  render() {
    return (
      <View style={styles.container}>
        <TextInput
          style={styles.input}
          onChangeText={(text) => this.setState({text: text})}
          value={this.state.text}
        />
        <QRCode
          value={this.state.text}
          size={200}
          bgColor='purple'
          fgColor='white'/>
      </View>
    );
  };
}
 
const styles = StyleSheet.create({
    container: {
        flex: 1,
        backgroundColor: 'white',
        alignItems: 'center',
        justifyContent: 'center'
    },
 
    input: {
        height: 40,
        borderColor: 'gray',
        borderWidth: 1,
        margin: 10,
        borderRadius: 5,
        padding: 5,
    }
});
 
AppRegistry.registerComponent('HelloWorld', () => HelloWorld);
 
module.exports = HelloWorld;

```
* [react-native-qrcode-scanner](https://www.npmjs.com/package/react-native-qrcode-scanner)
## Camera
* [youTube Resource](https://www.youtube.com/watch?v=S-HVfH7BVIQ) how to use camera / 
### `BarCodeScanner`
* [barCodeScanner with qr capability](https://docs.expo.io/versions/latest/sdk/bar-code-scanner/)