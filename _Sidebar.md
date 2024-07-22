function sendAudioToRecognize(audioBlob) {
    let formData = new FormData();
    formData.append('audio', audioBlob, 'audio.wav');

    $.ajax({
        type: 'POST',
        url: '/recognize',
        data: formData,
        processData: false,
        contentType: false,
        success: function(response) {
            if (response.recognized_text) {
                document.getElementById('recognized-text').innerText = response.recognized_text;
                translateText(response.recognized_text);
            } else {
                console.error('Recognition failed');
            }
        },
        error: function(error) {
            console.error('Error:', error);
        }
    });
}
