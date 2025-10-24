A protocol for interacting with cloud-based features of the framework.
Using this Delegate asumes you have been given access to AiFi Database

# Summary
| Public method | |
| -------------- | --------------- |
| Void | [`aiFiCloud_firebaseLog(dataCollection: String, logData: [String: Any])`](#aiFiCloud_firebaseLog)<br> Logs data to Firebase.|
| Void | [`aiFiCloud_firebaseFetchDocument(fromCollection collection: String, documentId: String, completion: @escaping (Result<[String: Any], Error>) -> Void)`](#aiFiCloud_firebaseFetchDocument)<br>Fetches a document from a Firebase collection.|


# Public method
### aiFiCloud_firebaseLog
Logs data to Firebase.
```Swift
func aiFiCloud_firebaseLog(dataCollection: String, logData: [String: Any])
```
| Parameters | |
| -------------- | --------------- |
| String | dataCollection: The name of the Firebase collection.|
| [String: Any] | logData: A dictionary containing the log data.|

### aiFiCloud_firebaseFetchDocument
Fetches a document from a Firebase collection.
```Swift
func aiFiCloud_firebaseFetchDocument(fromCollection collection: String, documentId: String, completion: @escaping (Result<[String: Any], Error>) -> Void)
```
| Parameters | |
| -------------- | --------------- |
| String | fromCollection: The name of the collection.|
| String | documentId: The ID of the document.|
| @escaping (Result<[String: Any], Error>) -> Void| completion: A closure called upon completion with a Result containing either a dictionary or an error.|
